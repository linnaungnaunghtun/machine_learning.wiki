# MLE, Data Scientist, Data Engineer... how do these roles differ?
<img width="954" height="512" alt="Screenshot 2026-01-19 at 2 26 31 PM" src="https://github.com/user-attachments/assets/14e659b3-984f-4eec-b0bf-b5fae8c94d34" />


# PurrspectiveAI: Machine Learning Engineering in action!

To put this app together, Bruno (DS) and Carina (DE) work together on the data acquisition. They scrape data on shelters in New York City for starters. Bruno works on finding a 
Preview: Docs Machine learning is a branch of artificial intelligence that enables systems to learn from data and make predictions or decisions without explicit programming.
 model that identifies the closest shelter to a geographic location within NYC. Carina builds a data engineering system that takes in three major inputs in real time: alerts from folks who find abandoned cats; locations of shelters across NYC; pet adopters and their preferences. Carina’s system is designed to output a suitable candidate for cat adoption or a shelter to temporarily host the cat.


Meanwhile, Anjali (MLE) scopes out the design for a machine learning system that can run Bruno’s (DS) model on scale. After all, the point is to not just solve this problem in NYC but in all cities across the world! Anjali decides on using [Digital Ocean](https://www.digitalocean.com/) as the cloud provider that she would deploy the model on. She begins to build a machine learning pipeline using [PySpark](https://spark.apache.org/docs/latest/api/python/index.html)  intended to incorporate Bruno’s machine learning model that will sit within Carina’s larger data engineering design.
