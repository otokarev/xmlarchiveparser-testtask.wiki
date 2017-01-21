# Task List
* [x] C* cluster deployment
* [x] A library to handle data in the cluster
  * [x] Store `items`
  * [x] Retrieve `items` by external `itemId`
* [x] Test data
  * XML `items'` batch generator
    * Extra models for test data
      * [x] Batch
      * [x] ItemBase
      * [x] ItemUpdate
  * [x] XML converter
  * [x] ZIP-archieves of batches generator
* [ ] ZIP-archieves parser
* [ ] Elasticsearch connector module
* [ ] Overall data acquisition pipleline
* Refactoring:
  * [ ] Make all services works through Akka Streams
    * [ ] Test plan: What to achieve?

# Pages
[[Project Description|Project Description]]

[[Input Data Format|Input Data Format]]

[[Cassandra Cluster Deployment|Cassandra Cluster Deployment]]

[[Database Schema|Database Schema]]

[[Data Modelling]]
