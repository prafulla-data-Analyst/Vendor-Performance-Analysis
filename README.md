# Vendor-Performance-Analysis
Evaluating Vendors based on Quality, Delivery Time and Cost Efficiency

 Vendor Performance Analysis
 Objective

Evaluate vendor performance based on quality, delivery efficiency, and supply capacity to support better procurement decisions.

Dataset

The dataset contains vendor-level transactional data with the following fields:

Vendor
Region
Product
Supply Quantity
Defective Quantity
Delivery Days
Cost per Unit

Data Preparation
Verified data structure and completeness
No missing values identified
Standardized numerical fields for analysis
⚙️ Feature Engineering
Defect Rate = Defective Quantity / Supply Quantity
Total Cost = Supply Quantity × Cost per Unit
Delivery Status = On-Time / Delayed (based on delivery days)

Analysis Performed
Vendor-wise aggregation of supply, defects, and delivery performance
Weighted defect rate calculation
Comparative evaluation of vendors across:
Quality (Defect Rate)
Delivery (Average Delivery Days)
Capacity (Supply Quantity)

Vendor Scoring Model
A composite score was created using:

Quality Score (lower defects preferred)
Delivery Score (faster delivery preferred)
Supply Score (higher capacity preferred)

This helps identify the overall best-performing vendor.

Visualizations
Defect Rate by Vendor (Bar Chart)
Supply Quantity by Vendor (Bar Chart)
Delivery Performance (Pie Chart)
Key Insights
Vendor V1 has the highest supply capacity.
Vendor V2 shows higher delivery delays, indicating reliability concerns.
Vendor V3 has the lowest defect rate, making it the most quality-efficient vendor.
Vendor selection should consider a balance between quality, cost, and delivery.
A scoring model provides a structured approach to vendor evaluation.

 Tools Used
Python
Pandas
NumPy
Matplotlib
