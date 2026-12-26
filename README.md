# LGBT+ Members of Parliament dataset

![](https://www.lgbt.mp/assets/images/site/social-media.png)

This dataset was created to publicly record how many Members of Parliament sitting in the UK Parliament’s House of Commons are LGBT+.

The dataset shows Members of Parliament who are ‘out’ as lesbian, gay, bisexual, trans or with another minority sexual orientation or gender identity.

Members of Parliament are only included where it is clear that the individual has made an affirmative decision to reveal their identity publicly. This information has been collated from internet searches and publicly available information. Members of Parliament are only listed if a reliable source has been found to verify the individual’s identity. These sources might include media reporting or personal testimony.

## See the dataset

[www.lgbt.mp](https://www.lgbt.mp) shows the LGBT+ MPs who are in the House of Commons today. This might differ from the number of MPs who were elected at the start of a Parliament.

The [parliaments page](https://www.lgbt.mp/parliament/) shows how many LGBT+ MPs there were on the day each Parliament started, and on the day it was dissolved.

## Use the data

| File | What it contains |
|---|---|
| [`_data/members.csv`](_data/members.csv) | Every MP in the dataset, and the source for their inclusion |
| [`_data/parliaments.json`](_data/parliaments.json) | The start and end dates of each Parliament |
| [`change-log.md`](change-log.md) | Changes to the dataset and website |

### Columns in `members.csv`

| Column | What it contains |
|---|---|
| `firstName`, `lastName` | The MP’s name |
| `ID` | The MP’s ID in the [UK Parliament Members API](https://members-api.parliament.uk/), which you can use to look up their party, constituency and posts |
| `identity` | How the MP describes their identity. This is blank for most MPs |
| `sourceDescription` | The name of the source |
| `sourceDate` | The date of the source (YYYY-MM-DD) |
| `sourceURL` | A link to the source |
| `sourceNotes` | Any more information about the source |

## Contribute to the dataset

You can suggest additions, amendments or removals of information from this dataset using GitHub Issues.

- [Add an MP to the dataset](https://github.com/johnpeart/lgbt-mp/issues/new?assignees=johnpeart&labels=Add+MP&projects=&template=add-mp.yml&title=Add+an+MP%3A+%5BReplace+with+full+name+of+MP%5D)
- [Remove an MP from the dataset](https://github.com/johnpeart/lgbt-mp/issues/new?assignees=johnpeart&labels=Remove+MP&projects=&template=remove-mp.yml&title=Remove+an+MP%3A+%5BReplace+with+full+name+of+MP%5D)
- [Update an MP in the dataset](https://github.com/johnpeart/lgbt-mp/issues/new?assignees=johnpeart&labels=Edit+MP&projects=&template=update-mp.yml&title=Update+an+MP%3A+%5BReplace+with+full+name+of+MP%5D)

You can also raise a pull request to change the dataset directly. Changes to `main` are published to [www.lgbt.mp](https://www.lgbt.mp) automatically.

## Licence

The dataset is available under the [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](LICENSE.txt) licence. If you use it, please [reference it](https://www.lgbt.mp/licenses-and-attribution/).

The website adds information and portraits from the UK Parliament Members API, under the [Open Parliament Licence](https://www.parliament.uk/site-information/copyright-parliament/open-parliament-licence/). They aren’t part of this dataset.
