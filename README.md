# Time Range Merger

A JavaScript utility that merges time ranges based on a threshold value. This tool is useful when you need to combine time ranges that are either overlapping or are within a specified proximity to each other.

## Features

- Merges overlapping time ranges
- Combines ranges that are within a specified threshold of each other
- Handles unsorted input ranges
- Returns sorted, non-overlapping merged ranges

## Usage

The `mergeTimeRanges` function takes two parameters:
- `ranges`: An array of time ranges, where each range is an array of two numbers `[start, end]`
- `threshold`: The maximum gap (in milliseconds) allowed between ranges to be merged

```javascript
const { mergeTimeRanges } = require('./mergeTimeRanges');

const ranges = [
    [1000, 2000],
    [2500, 4000],
    [3900, 4100],
    [8000, 9000],
    [9050, 9500]
];
const threshold = 200; 

const mergedRanges = mergeTimeRanges(ranges, threshold);
```

## How to Run

1. Make sure you have Node.js installed on your system
2. Clone or download this repository
3. Navigate to the project directory
4. Run the test file:
   ```bash
   node test.js
   ```

## Example Output

```javascript
Input ranges: [
  [1000, 2000],
  [2500, 4000],
  [3900, 4100],
  [8000, 9000],
  [9050, 9500]
]
Threshold: 200
Merged ranges: [
  [1000, 2000],
  [2500, 4100],
  [8000, 9500]
]
```

## How It Works

1. The ranges are first sorted by start time
2. The algorithm then iterates through the sorted ranges
3. Ranges are merged if:
   - They overlap, OR
   - The gap between them is less than or equal to the specified threshold
4. The result is a new array of merged, non-overlapping ranges

## Requirements

- Node.js (any recent version)