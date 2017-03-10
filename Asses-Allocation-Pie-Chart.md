```javascript
var colors = Highcharts.getOptions().colors,
    categories = ['Stocks', 'Bonds'],
    data = [{
        y: 80,
        color: colors[0],
        drilldown: {
            name: 'Stocks',
            categories: ['ComStage MSCI World TRN UCITS ETF', 'ComStage MSCI Emerging Markets TRN UCITS ETF'],
            data: [56, 24],
            color: colors[0]
        }
    },  {
        y: 20,
        color: colors[4],
        drilldown: {
            name: 'Bonds',
            categories: ['ComStage iBoxx EUR Liquid Sovereigns Diversified Overall TR UCITS ETF'],
            data: [20],
            color: colors[4]
        }
    }],
    browserData = [],
    versionsData = [],
    i,
    j,
    dataLen = data.length,
    drillDataLen,
    brightness;


// Build the data arrays
for (i = 0; i < dataLen; i += 1) {

    // add browser data
    browserData.push({
        name: categories[i],
        y: data[i].y,
        color: data[i].color
    });

    // add version data
    drillDataLen = data[i].drilldown.data.length;
    for (j = 0; j < drillDataLen; j += 1) {
        brightness = 0.2 - (j / drillDataLen) / 5;
        versionsData.push({
            name: data[i].drilldown.categories[j],
            y: data[i].drilldown.data[j],
            color: Highcharts.Color(data[i].color).brighten(brightness).get()
        });
    }
}

// Create the chart
Highcharts.chart('container', {
    chart: {
        type: 'pie'
    },
    title: {
        text: 'Asset Allocation'
    },
    subtitle: {
        text: 'FobFolio'
    },
    yAxis: {
        title: {
            text: 'Total percent market share'
        }
    },
    plotOptions: {
        pie: {
            shadow: true,
            center: ['50%', '50%']
        }
    },
    tooltip: {
        valueSuffix: '%'
    },
    series: [{
        name: 'Browsers',
        data: browserData,
        size: '40%',
        dataLabels: {
            formatter: function () {
                return this.y > 5 ? this.point.name : null;
            },
            color: '#ffffff',
            distance: -20
        }
    }, {
        name: 'Versions',
        data: versionsData,
        size: '100%',
        innerSize: '60%',
        dataLabels: {
            formatter: function () {
                // display only if larger than 1
                return this.y > 1 ? '<b>' + this.point.name + ':</b> ' + this.y + '%' : null;
            }
        }
    }]
});
```