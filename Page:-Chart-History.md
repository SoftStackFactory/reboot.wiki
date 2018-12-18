# What is the chart history page?
This page contains an overview of responses from the self-assessment in the app. It will query the database (via the ChartProvider) to return a list of all responses the user has entered into the app, the data is then turned into a chart visualization as well as a table visualization.

## Features:
**Chart**
The chart was created using [ChartsJS](https://www.chartjs.org/docs/latest/charts/line.html), it uses a line chart to display the 8 key areas a user can rate themselves over time.
***

The History page is comprised of two main components, the **ChartData function** which takes the data from the provider as an argument ("res"), it then parses that data into the format that the Chart can use to draw the required lines.

**IMPORTANT - The chartData function calls the generateChart function once the data is ready to be used by the chart, if it is not done in this order the chart will not draw correctly.**

See the Data Requirements section below for more details on the 'res' argument.

`chartData(res){
  let dates = res.map(day => day.date).sort()
  let values = (index) => {
    let value = res.map(val => val.value[index])
    return value
  }
  **this.generateChart(dates, values)**
}
  lineChartData = {
    labels: [],
    datasets:[]
  }
  lineChartOptions = {
    elements: {
      line:{
        fill: false
      }
    },
      scales: {
      xAxes:[{
        stacked: true
        }
      ],
      yAxes: [{
        ticks: {
          min: 0,
          max: 10,
          beginAtZero: true,
          maxTicksLimit: 10,
          stepSize: 1,
        }
      }]
    }
  }`

The **generateChart function** is the second main component, this is the real heart of the chart drawing process, it takes two arguments, the dates and values from the chartData function. The data is then assigned to the proper axis in the chart and drawn in the `<chart></chart>` element on the .html file.

  ` generateChart = (dates, values) => {`
    `let ctx = this.lineChart.nativeElement;`
    `const myLineChart = new Chart(ctx, {`
      `type:'line',`
      `data:  this.lineChartData,`
      `options: this.lineChartOptions`
    `})`
    `this.lineChartData.labels.push(...dates)`
    `for(let i = 0; i < 8; i++){`
      `let item = {`
      `label: this.labels[i],`
      `data: values(i),`
      `borderColor: this.lineColors[i]`
      `}`
      `this.lineChartData.datasets.push(item)`
    `}`
    `this.lineChartData.datasets.forEach(val => this.dataArrays.push(val.data))`
    `myLineChart.update()`
  `}`

### Table
The second component on this page is a table that takes the same information and displays it in an easy to read, dynamic table. All of the login for this is handled using ngFor & ngIf in the .html file.

***

`          <table id="self-assessment-table">
            <tr>
              <td></td>
              <th scope="col" *ngFor="let label of labels">{{label}}</th>
            </tr>
            <tr *ngFor="let date of history; let odd = odd; let even = even" [ngClass]="{odd: odd, even:even}">
              <th>{{date.date}}</th>
              <td *ngFor="let val of date.value">{{val}}</td>
            </tr>
          </table>`

### Data requirements
The Chart history page takes the object that is returned from the database when called in the chart provider, this is the data model used in the database:
`  "properties": {
    "date": {
      "type": "date",
      "required": true
    },
    "data": {
      "type": {
        "Career": "number", 
        "Finances": "number",
        "PersonalGrowth": "number", 
        "Health": "number", 
        "Family": "number",
        "Relationships": "number", 
        "SocialLife": "number", 
        "Attitude": "number"
      },
      "required": true
    }
  },
`
### Inside of the .ts file the data is subscribed to from the provider:

`  constructor(public navCtrl: NavController, public navParams: NavParams, public chartProvider: ChartProvider) {
    this.chartProvider.getChartHistory().subscribe(res=>{
      this.history = res;
      this.chartData(res)
    })
}
`