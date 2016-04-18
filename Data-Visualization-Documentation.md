### Plans for Data Visualization
Over the course of the next few weeks we plan on implementing data visualization in the following three categories:


#### Temporal Graphs
Mainly utilizing line graphs, this category encompasses all charts whose datasets vary over time. Examples include queries such as:
  - How has the average and median age of company x's employees changed over the past 30 years?
  - How has the average and median salary of company x's employees changed over the past 30 years?
  - How does company x's growth in size (as measured by employee count) compared with company y's over the past 10 years?

![Line Graph](http://i.imgur.com/SLKB8UD.png)

#### Snapshot Graphs
Utilizing bar, pie, and polar area charts, these graphs are meant to help make sense of a user's (either a person or company) information at a specific point in time. Examples include:
  - A breakdown of company employees by gender.
  - A breakdown of company employees by age.
  - A breakdown of company employees by position.
  - A breakdown of a user's skills by type.

![Snapshot Graphs](http://i.imgur.com/dYZQxP1.png)

#### Meta (Analysis) Graphs
These graphs are meant to illustrate user activity on the site. They would only be available to administrators and companies (to view data concerning their company only) through an admin dashboard. Examples of queries include:
  - Traffic en route to a company's page over the past week/month/year/etc.
  - Total site traffic
  - Total traffic grouped by month
![Meta Graphs](https://www.dropbox.com/s/75r7s7awl9id0ag/Screenshot%202016-04-18%2000.24.32.png?dl=0)


---

#### Technologies Used
Aside from the basic LAMP stack driving our application, data visualization will be driven by [AngularJS](https://angularjs.org/) and [Chart.js](http://www.chartjs.org/), conveniently brought together in one library : [angular-chart.js](http://jtblin.github.io/angular-chart.js/)
