# ISM2411 Lab 14 — Clean a Messy Sales CSV, 
Wasee Jafri
python3 lab14_cleaning.py
### Reflection

**1. Which of the three cleaning decisions — drop, fill, or flag — feels most ambiguous to you? What additional information would you want before making that call on real data?**

The most ambiguous decision for me is whether to fill or drop missing values. Filling missing quantities with the mean helps keep more orders in the dataset, but the average might not accurately represent what a customer actually purchased. Before making this decision with real business data, I would want to know why the information is missing and whether the original order records could be recovered.

**2. Look at your comments. If someone who didn't know the dataset read your script, would they understand why you made each decision? Revise any comment that only says what you did without saying why.**

Yes, my comments explain why I made each cleaning decision. For example, I explained that missing order IDs and order dates were dropped because they are necessary to identify and track orders. I also explained that negative revenue was kept because it represents customer returns and actual money refunded to customers.

**3. After running describe(), what is the most important thing you noticed about this dataset that you did not expect when you first loaded it?**

The most surprising thing I noticed was the quantity of 9,999. It was much higher than the other order quantities and made the average misleading. The mean quantity sold was approximately 11.56, while the median was only 3. This showed me how an unrealistic value can affect the statistics and make the data harder to interpret. I also noticed that negative revenue represented customer returns rather than incorrect information.
