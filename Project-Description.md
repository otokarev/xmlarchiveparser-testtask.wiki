# Main User Stories
1. An application starts as `./application --batch-dir=./some-dir/`
   1. The application reads the `batch-dir/` contents
      1. Picks out `batch_archive_daily-<YYYY-MM-DD>.zip` from it
      1. Sort the lines ascending by date suffix fraction (`<YYYY-MM-DD>`)
   1. The application one by one:
      1. Unzip `batch_archive_daily-<YYYY-MM-DD>.zip` file
      1. Split the archive contents into XML-batches `batch-<YYYY-MM-DD>.XML`
   1. The application for every `batch-<YYYY-MM-DD>.XML`
      1. Parses the file
      1. Stores the content into C*
      1. Stores the content into Elasticsearch

1. An application retrieve last `item` data by its `itemId` (ref. to [[Input Data Format]])
   ```shell
   ./application --item-id=N --last
   ```
1. An application retrieve all `item` versions sorted by `modifiedAt` (ref. to [[Input Data Format]])
   
   ```shell
   ./application --item-id=N --sorted-modified-at=desc
   ```