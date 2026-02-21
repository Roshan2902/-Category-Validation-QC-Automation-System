**🔍 Category Validation & QC Automation System**
**📌 Project Overview**
    This project focuses on improving product categorization accuracy by identifying incorrectly classified products.
    During ML-based categorization, some relevant product titles were incorrectly marked as “Irrelevant.” To solve this, I developed a keyword-based validation system to automatically detect and flag such misclassifications.

**🎯 Problem Statement**
    The ML classification model sometimes categorized valid products as “Irrelevant.”
    This created issues in reporting and dashboard accuracy.
    The goal was to build an automated QC system that:
    Re-checks product titles
    Validates categorization
    Flags potential misclassifications

**🛠️ Approach**
    Created a list of relevant keywords for each category.
    Built logic to scan product titles using keyword matching.
    If a product marked as “Irrelevant” contained relevant keywords, it was flagged.
    Generated a validation report highlighting mismatched categorization.

**⚙️ Technologies Used**
    Python
    Pandas
    Regex
    Keyword-based matching logic

**📊 Impact**
    Reduced false “Irrelevant” classifications
    Improved categorization accuracy
    Increased reliability of reporting dashboards
    Strengthened overall data quality

**🎯 Conclusion**
    This project demonstrates how rule-based validation can enhance ML model outputs and improve business data reliability.
    It adds a strong Quality Control layer to the product classification system.
