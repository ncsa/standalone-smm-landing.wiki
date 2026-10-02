This guide shows how to add a new analysis, such as a new NLP method, to SMILE. An analysis has two parts:

1. **An analysis container** in [standalone-smm-analytics](https://github.com/ncsa/standalone-smm-analytics), holding your Python code wrapped in a standard `algorithm(df, params)` function.
2. **A config file** in [standalone-smm-smile](https://github.com/ncsa/standalone-smm-smile) that describes the analysis page, its inputs, and its outputs. SMILE builds the page from this file, so you don't write any frontend code for a standard analysis.

## How an analysis runs

1. At startup, SMILE reads every JSON file in `www/routes/analyses/` and creates two routes for each: `GET /<path>` renders the analysis form, and `POST /<path>` runs the analysis.
2. The user picks a dataset (collected social media data or an imported CSV), fills in the form, and clicks **Submit**.
3. The browser compares the number of rows in the dataset with the config's `cutoff`:
   - **Real-time mode** (small datasets): SMILE sends the parameters to the analysis's RabbitMQ queue and waits for the reply. The results appear on the page.
   - **Background mode** (large datasets): SMILE sends a command to the same queue and returns immediately. The container runs the analysis and emails the user a link to the results when it finishes.
4. In both modes, the analysis container:
   1. downloads the input CSV from storage (MinIO) into a pandas DataFrame;
   2. calls **your** `algorithm(df, params)`;
   3. saves each entry of the returned dictionary as a file in storage;
   4. returns the file URLs to SMILE (real-time) or emails them (background).
5. SMILE displays the results as downloads, table previews, and interactive charts, according to the `results` section of the config file.

The RabbitMQ handling, storage, and email code is the same in every analysis container. In practice, you copy an existing analysis and replace the algorithm.

## 1. Plan the analysis

Before writing code, decide:

- **Inputs:** which parameters the user sets, and how each appears in the form (dropdown, slider, text box, or file upload).
- **Outputs:** which files the analysis produces, and whether each should be offered for download, previewed as a table, or displayed as a chart.
- **Run mode:** whether the analysis is quick enough to run in real time, needs background mode, or should switch between them at a row-count cutoff.
- **Naming:** a URL `path` (for example `sentiment`), a page `title`, a result folder (`/NLP/sentiment/`), and a RabbitMQ queue name (`sentiment_analysis`). Every input in the form needs a unique `id`.

## 2. Write `algorithm.py`

Every analysis exposes one entry point:

```python
def algorithm(df, params):
    """
    :param df: pandas DataFrame containing the complete input dataset
    :param params: dict of parameters; see below
    :return: dict of { output_name: output_content }
    """
```

**`df`** is the selected dataset. All values are strings, and the first row of the CSV becomes the column names.

**`params`** contains your own form inputs (the config file's `args`) plus these defaults supplied by SMILE:

| Key | Meaning |
|---|---|
| `column` | The column the user chose to analyze, for example `text` for tweets. Almost every text analysis needs this. |
| `remoteReadPath` | Storage folder of the input dataset |
| `resultPath` | The config's `result_path` |
| `s3FolderName` | The user's storage folder (their user name or email) |
| `uid` | Unique ID of this run |
| `email`, `sessionURL` | Background mode only, used for the notification email |

**The returned dictionary** maps output names to content. Each key becomes a file name, and the file type follows from the value type:

| Value type | Saved as | Typical use |
|---|---|---|
| `dict` | `.json` | Summary statistics |
| `str` | `.html` | Interactive charts (see [Charts](#charts)) |
| `list` of `list`s or `tuple`s | `.csv` | Tables. Make the first row the header. |
| generator of strings | `.gml` (key `gephi`) or `.net` (key `pajek`) | Network files |
| anything else | `.pickle` | Models and other Python objects |

Convert DataFrames to a list of rows before returning them, for example with `[df.columns.tolist()] + df.values.tolist()`. The current save helper doesn't write DataFrames to the right location. Output names must be unique, and they must match the `acronym` values in the config file's `results` section.

Here is the sentiment analysis implementation, which keeps the analysis logic in its own module and uses `algorithm()` as a thin wrapper:

```python
import plot
from sentiment_analysis import Sentiment


def algorithm(df, params):
    output = {}

    SA = Sentiment(df, params['column'])

    sentiment_sentence, sentiment_doc = SA.sentiment(params['algorithm'])
    output['sentiment'] = sentiment_sentence   # list of rows -> sentiment.csv
    output['doc'] = sentiment_doc              # dict -> doc.json

    if params['algorithm'] == 'vader':
        output['negation'] = SA.negated()
        output['allcap'] = SA.allcap()

    labels = ['negative', 'neutral', 'positive']
    values = [sentiment_doc['neg'], sentiment_doc['neu'], sentiment_doc['pos']]
    output['div'] = plot.plot_pie_chart(labels, values,
                                        title='Sentiment of the dataset')  # str -> div.html

    return output
```

### Test it on its own

You don't need the rest of SMILE to test your algorithm. Add a `__main__` block that loads a CSV and calls `algorithm()` directly. A good test file is a dataset you collected in SMILE and downloaded from the **Past Results** page, so the columns match what the algorithm will see in production.

```python
if __name__ == '__main__':
    import pandas as pd

    df = pd.read_csv('example_dataset.csv', dtype=str)
    params = {
        "column": "text",       # the column to analyze
        "algorithm": "vader",   # your own args
    }

    output = algorithm(df, params)
    print(output.keys())
```

Run it with `python3 algorithm.py`.

### Charts

To show an interactive chart, return an HTML string, ideally a `<div>` rather than a full HTML page, and mark that output with `"img": true` in the config. The `plot.py` helper included in each analysis container builds [Plotly](https://plotly.com/python/) charts for you:

| Function | Produces |
|---|---|
| `plot.plot_pie_chart(labels, values, title)` | Pie chart. `labels` and `values` must be the same length. |
| `plot.plot_bar_chart(index, counts, title)` | Bar chart with `index` on the x-axis and `counts` on the y-axis |
| `plot.plot_network(graph, layout, relationships, title)` | Network chart from a `networkx` graph. `layout` is one of `spring`, `circular`, `fruchterman`, `random`, `shell`, `spectral`. |

For other chart types, use Plotly directly and return a div:

```python
from plotly.offline import plot

div = plot(fig, output_type='div', image='png', auto_open=False,
           image_filename='plot_img')
```

## 3. Package it as a container

1. In [standalone-smm-analytics](https://github.com/ncsa/standalone-smm-analytics), copy an existing analysis folder under `containerized_analytics/smile/`. `preprocessing/` is a simple starting point.
2. Replace `algorithm.py` and the analysis-specific modules (in `preprocessing/`, that's `preprocessing.py` and its word lists) with your own. Leave the shared files (`rabbitmq_handler.py`, `batch_function.py`, `dataset.py`, `writeToS3.py`, `notification.py`, `plot.py`, the cache-cleanup cron files) unchanged.
3. List your dependencies with pinned versions in `requirement.txt`, keeping the ones the shared files need (`pandas`, `pika`, `boto3`, `plotly`, `networkx`):

   ```
   nltk==3.2.5
   pandas==1.1.3
   plotly==2.7.0
   boto3>=1.6.11
   pika>=1.1.0
   networkx==1.11
   ```

4. Update the `Dockerfile` if you need system packages or model downloads, then build:

   ```bash
   docker build -t socialmediamacroscope/<your_analysis>:latest .
   ```

5. Add your folder to the build matrix in `.github/workflows/docker.yml` so CI builds and publishes the image.

## 4. Write the config file

Add `<your_analysis>.json` to `www/routes/analyses/` in [standalone-smm-smile](https://github.com/ncsa/standalone-smm-smile). The [Analysis Config File Reference](Analysis-Config-File-Reference) documents every field. Starting from one of the existing configs there (`sentiment.json` is a good one) is the fastest route.

The pieces that must line up are:
- each entry in `args` matches an input `id` in the form and a key your algorithm reads from `params`;
- each `results[].acronym` matches a key in the dictionary your algorithm returns;
- `post.rabbitmq_queue` matches the `QUEUE_NAME` your container listens on.

## 5. Wire it into the deployment

Add a service for your container to `docker-compose-smile.yml` in [smm-deployment](https://github.com/ncsa/smm-deployment), modeled on the existing `algorithm-*` services:

```yaml
  algorithm-your-analysis:
    image: socialmediamacroscope/your_analysis:${YOUR_ANALYSIS_TAG}
    depends_on:
      - rabbitmq
      - minio
    command: python ./rabbitmq_handler.py
    environment:
      - MINIO_PUBLIC_ACCESS_URL=${MINIO_PUBLIC_ACCESS_URL}
      - RABBITMQ_HOST=${RABBITMQ_HOST}
      - AWS_ACCESSKEY=${AWS_ACCESSKEY}
      - AWS_ACCESSKEYSECRET=${AWS_ACCESSKEYSECRET}
      - BUCKET_NAME=${BUCKET_NAME}
      - QUEUE_NAME=your_analysis        # must equal post.rabbitmq_queue
      - EMAIL_HOST=${EMAIL_HOST}
      - EMAIL_PORT=${EMAIL_PORT}
      - EMAIL_FROM_ADDRESS=${EMAIL_FROM_ADDRESS}
      - EMAIL_PASSWORD=${EMAIL_PASSWORD}
    restart: unless-stopped
```

Add the image tag to `docker/smile/config.txt`. For Kubernetes, add a matching deployment under `charts/smile/templates/` and its values to `values.yaml`.

Restart SMILE. Your analysis appears in the **Analytics Tools** menu and on the home page.

Then open pull requests against the repositories you changed. See [Contributing](Contributing).
