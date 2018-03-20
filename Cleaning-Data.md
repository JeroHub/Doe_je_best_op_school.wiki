### Removing outliers

Here I added the cleaning function from TOAL `TagFreq.clean`.  This removes outliers by the following steps:
1. Convert TOA data from radians to Delta radians (from both sides of each data point, so "peaks" in data are clearly identifiable from a "ledge").
2. Calculate mean and SD, and use to make a guassian distribution
3. Remove all points that lie outside a certain z-score of the guassian distribution.
4. Repeat steps until no more points are removed.

This process essentially fits the delta TOA data to a normal distribution, by giving a z of 1.96. you are removing all points outside the 95th percentile.

If z is set too low, points will be removed very aggressively.  Also, this should work better on longer segments with more points, where you can set a lower z-score as the outliers will be identified more accurately.


Images below show results from cleaning.  Here, the first TOA for each period is assumed to be the true... then the outlier filter is applied (as described above).  Dots with red outlines are identified as outliers and removed.

![proofing_at17s013410100 rat_120_0_2018-03-20 03 45 06_clean_segment-7](https://user-images.githubusercontent.com/6226719/37652062-7b3b9518-2c3a-11e8-9d0d-e2df73ed5215.png)
![proofing_at17s013410100 rat_120_0_2018-03-20 03 45 06_clean_segment-13](https://user-images.githubusercontent.com/6226719/37652070-83943f94-2c3a-11e8-8cbe-792fb7452241.png)
![proofing_at17s013410100 rat_60_0_2018-03-20 02 50 41_clean_segment-41](https://user-images.githubusercontent.com/6226719/37652081-9575cf98-2c3a-11e8-9f43-47c588448399.png)
![proofing_at17s013410100 rat_60_0_2018-03-20 02 50 41_clean_segment-27](https://user-images.githubusercontent.com/6226719/37652087-999c3aee-2c3a-11e8-9dc9-578a8733eecd.png)

### Segment Detectability

I also added "Detectability" measures (periods with detections / total periods) to each segment in the results table.  When there are too few samples, outlier removal will not work... we can use this to keep track of which segments may be messing up our data... for instance... we may analyse in 60 second chunks, and decide to remove any which have a hydrophone detectability < 40%, as the data cannot be trusted with so few points. 


![image](https://user-images.githubusercontent.com/6226719/37652581-467c78a4-2c3c-11e8-9288-f5a814e015e0.png)

