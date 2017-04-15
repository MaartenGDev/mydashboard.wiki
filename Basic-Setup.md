# Collection Types
The dashboard consists of so called "collections". Each collection is a representation of data. A collection can have the following types:
- Cards
  - Text Cards
  - Image Cards
- Charts
  - Line Chart
  - Bar Chart
- Table
  - Basic table

Each collection has a source, the source is an url to an API. Each time the dashboard loads, it sends a GET request to the configured endpoint. 

# Collection Api format
All configured sources should return `JSON`.

# Collection Api Examples
## Card collection API
```js
[
  {
    image: "https://source.unsplash.com/random",
    title: "My first card",
    description: "This is my first card"
  },
  {
    image: "https://source.unsplash.com/random",
    title: "My second card",
    description: "Another hello world here?"
  },
  {
    image: "https://source.unsplash.com/random",
    title: "My second card",
    description: "Last card"
  }
]
```
### Example
![Card Example](https://raw.githubusercontent.com/MaartenGDev/mydashboard/master/docs/images/collections/card.png)

## Chart collection API
```js
{
  title: "Programming Languages",
  labels: [
    "JavaScript",
    "SQL",
    "Java",
    "C#",
    "Python",
    "PHP"
  ],
  data: [
    62,
    51,
    39,
    34,
    32,
    28
  ]
}

```
### Example
![Chart example](https://raw.githubusercontent.com/MaartenGDev/mydashboard/master/docs/images/collections/chart.png)

## Table collection API
```js
{
  columns: [
    {
      name: "Title"
    },
    {
      name: "Description"
    },
    {
      name: "Count"
    },
  ],
  rows: [
    [
      "First Row - Title Column",
      "First Row - Description Column",
      "First Row - Count Column"
    ],
    [
      "Second Row - Title Column",
      "Second Row - Description Column",
      "Second Row - Count Column"
    ],
    [
      "Third Row - Title Column",
      "Third Row - Description Column",
      "Third Row - Count Column"
    ]
  ]
}
```
### Example
![Table example](https://raw.githubusercontent.com/MaartenGDev/mydashboard/master/docs/images/collections/table.png)