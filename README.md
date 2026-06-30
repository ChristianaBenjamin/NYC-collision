# NYC-collision

## About project
Nyc Collisions  
Motor vehicle collisions reported by the New York City Police Department from January-August 2020. 
Each record represents an individual collision, including the date, time and location of the accident 
(borough, zip code, street name, latitude/longitude), vehicles and victims involved, and contributing 
factors.

## Key Metrics
1.Compare the % of total accidents by month. Do you notice any seasonal patterns? 
2.Break down accident frequency by day of week and hour of day. Based on this data, when do accidents 
occur most frequently? 
3.On which particular street were the most accidents reported? What does that represent as a % of all 
reported accidents? 
Question
4.  What was the most common contributing factor for the accidents reported in this sample (based on 
Vehicle 1)? What about fatal accidents specifically?

## Skills
-Data cleaning and transformation
-Data visualization
-Dax and quick measure
-Dashboard

## Visualization
![Dashboard preview](https://github.com/ChristianaBenjamin/NYC-collision/blob/main/NYC%20Collision.png)

## Analysis and Recommendation
### -Seasonal trends: accidents pick up as the weather warms
 Accident volume isn't flat throughout the year. It follows a clear seasonal rhythm. Winter months, especially January and February, see the fewest accidents, while activity climbs steadily and peaks in May and June, nearly 9.4% of all accidents compared to roughly 6.7% in the quietest winter months. This points to more vehicles, cyclists, and pedestrians on the road as the weather improves and daylight hours stretch out. Given this, safety campaigns and enforcement resources would have the most impact if ramped up heading into late spring and through the summer, rather than spread evenly across the year.
### -Friday afternoons are the riskiest window on the road
When you combine day of week with time of day, one window stands out clearly above the rest: Friday between 3pm and 6pm. This is likely the convergence of the regular afternoon commute with people leaving early or heading out for the weekend. Traffic enforcement and awareness efforts focused specifically on Friday afternoons would target the single highest-risk period identified in the data.
### -Highways carry more accidents  and more serious ones
Major highways and parkways, including Belt Parkway, the Long Island Expressway, and the Brooklyn-Queens Expressway, account for a disproportionate share of total accidents compared to ordinary city streets. They also tend to be more severe: Belt Parkway alone sees an injury rate of 41.7% versus the citywide average of 36.2%. Higher speeds and limited access points likely play a role here. This suggests that infrastructure investments like speed cameras, improved lighting, and stronger guardrails would be best prioritized along these specific highway corridors.
### -A quarter of all accidents have no recorded cause
Roughly 25% of all accidents, and nearly 30% of fatal ones, are logged with "Unspecified" as the contributing factor. That's a meaningful blind spot without knowing why a crash happened, it's hard to design a targeted fix for it. Strengthening officer training and reporting protocols at the scene could close this gap significantly, and would make future analyses like this one far more actionable.
### -Speed doesn't cause many accidents, but it makes them far more deadly
This was one of the more surprising patterns in the data. Driver inattention and distraction is the leading cause of accidents overall, but it's actually underrepresented among fatal crashes. Unsafe speed, on the other hand, is responsible for only 3.5% of accidents overall, yet it jumps to 21.7% of fatal ones, roughly six times its expected share. In short, distraction causes more accidents, but speed is what makes accidents deadly. Speed enforcement, even though it targets a relatively small share of incidents, may be one of the most effective levers available for reducing traffic deaths specifically.
