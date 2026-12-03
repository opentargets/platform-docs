---
description: How to find, inspect, collect and download datasets from the Datasets page
---

# Datasets page guide

The data downloads page has a way to collect several datasets and download them with one script.

### The page at a glance

<figure><img src="../.gitbook/assets/downloads-guide-01-overview.png" alt=""><figcaption></figcaption></figure>

1. **Search datasets** narrows the list by dataset name, id or description.
2. **Category** chips filter by category. Each shows how many datasets it holds.
3. **Cards / Network** switches between the card grid and the network of connected datasets.
4. **Your data bundle** opens your bag. A red counter shows how many datasets are in it.
5. **Schema** lists the columns of that dataset.
6. **Access data** gives the file locations and download commands for that dataset.
7. **Add** puts the dataset in your bag.

### Find a dataset <a href="#find-a-dataset" id="find-a-dataset"></a>

<figure><img src="../.gitbook/assets/downloads-guide-02-filter.png" alt=""><figcaption></figcaption></figure>

1. Select a category chip. It turns dark blue. Select it again, or its ✕, to remove it. With more than one chip selected, the list shows datasets in any of those categories.
2. The count shows how many of the total datasets match. **Clear all** removes the search text and every category.
3. A heading names the filter in use.
4. **Add all to bag** adds every dataset in the list in one step.

Type in **Search datasets** to narrow the list further. A dataset can belong to more than one category; each is shown as a coloured dot on the card. Select **more** to read a full description.

### Read a schema

Select **Schema** on a card.

<figure><img src="../.gitbook/assets/downloads-guide-03-schema.png" alt=""><figcaption></figcaption></figure>

1. One row per column, with its name, data type and description.
2. Nested fields are indented under their parent. Here `timeseries` holds `year`, `associationScore`, `novelty` and `yearlyEvidenceCount`.
3. **Access Data** switches to the access dialog for the same dataset.
4. The link icon gives a direct link to this schema.

### Access one dataset

Select **Access data** on a card.

<figure><img src="../.gitbook/assets/downloads-guide-04-access.png" alt=""><figcaption></figcaption></figure>

1. **File Location** gives the address of the dataset as a browsable link, an FTP location, a Google Cloud path or an AWS path.
2. **Access Script** gives a ready-made command for Rsync, Wget, the Google Cloud CLI or the AWS CLI.
3. The copy button copies the address or command shown.
4. **Show Schema** switches back to the schema.

### Collect several datasets

<figure><img src="../.gitbook/assets/downloads-guide-05-add.png" alt=""><figcaption></figcaption></figure>

1. Select **Add** on each dataset you need.
2. The button changes to **In bag**. Select it again to take the dataset out.
3. The counter on **Your data bundle** goes up.
4. A note confirms the dataset was added. **Open bag** shows the bag; **Keep browsing** closes the note.

To add a whole category, filter by it and select **Add all to bag** (see [Find a dataset](#find-a-dataset)).

### Use the access script

Select **Your data bundle** to open the bag.

<figure><img src="../.gitbook/assets/downloads-guide-06-bundle.png" alt=""><figcaption></figcaption></figure>

1. The datasets in your bag. **Schema** opens the schema; **Remove** takes the dataset out.
2. Choose a tool: **AWS CLI**, **Google Cloud CLI**, **Rsync** or **Wget**.
3. Copy the script and run it in a terminal.
4. **Empty bag** removes every dataset.

The script downloads each dataset in the bag from the current release into a folder of the same name in your working directory. It stops with a message if a download fails. The AWS CLI version uses `--no-sign-request`, so it needs no AWS account.

### Explore the network

Select **Network** to see how the datasets connect.

<figure><img src="../.gitbook/assets/downloads-guide-07-network.png" alt=""><figcaption></figcaption></figure>

1. The key to the category colours.
2. **All datasets** shows everything; **Bag** shows only what you have collected.
3. **−**, **+** and **Fit** zoom the canvas. Scrolling also zooms.
4. Each column is a category and each box a dataset. Lines join connected datasets. Hover a dataset to preview it.

#### Select a dataset

<figure><img src="../.gitbook/assets/downloads-guide-08-network-selected.png" alt=""><figcaption></figcaption></figure>

1. The selected dataset is named above the canvas. Its ✕, the Esc key or a click on the canvas clears the selection.
2. The dataset and its connections stay in colour; the rest fade.
3. The panel shows the category, name, id and description, with the same **Schema**, **Access data** and **Add** buttons as a card.
4. **Connected datasets** lists each connection, with **Add** or **In bag** beside it.

#### See your bag in the network

<figure><img src="../.gitbook/assets/downloads-guide-09-network-bag.png" alt=""><figcaption></figcaption></figure>

1. **Bag** shows the number of datasets collected. The line beside it gives the number of direct connections between them.
2. **In bag** is added to the key.
3. Datasets in the bag carry a tick. The rest fade.
