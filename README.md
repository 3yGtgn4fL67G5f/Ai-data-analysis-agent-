# Ai-data-analysis-agent-
AI Data Analysis Agent is a Python-based, LLM-inspired system that automates data cleaning, analysis, and insight generation from CSV files. It uses a modular agent architecture to produce human-readable insights, simulate ChatGPT-style reasoning, and support scalable AI-driven analytics workflows.
def llm_analyze(summary):
    insights = []

    rows = summary["rows"]
    cols = summary["columns"]

    insights.append(
        f"The dataset contains {rows} rows and {cols} columns."
    )

    if rows < 100:
        insights.append(
            "Dataset is small. Results may not generalize well."
        )
    elif rows < 1000:
        insights.append(
            "Dataset size is moderate. Trends are somewhat reliable."
        )
    else:
        insights.append(
            "Large dataset detected. Strong confidence in trends."
        )

    insights.append(
        "Numerical features show variation. Consider correlation analysis."
    )

    insights.append(
        "Next steps: feature scaling, outlier detection, or ML modeling."
    )

    return insights
    from agent.data_loader import load_data
from agent.cleaner import clean_data
from agent.analyzer import analyze_data
from agent.llm_agent import llm_analyze

df = load_data("data/sample_data.csv")
df = clean_data(df)

summary = analyze_data(df)
llm_insights = llm_analyze(summary)

print("\n📊 DATA SUMMARY")
print(summary)

print("\n🤖 LLM GENERATED INSIGHTS")
for insight in llm_insights:
    print("•", insight)
    📊 DATA SUMMARY
{'rows': 1500, 'columns': 6, ...}

🤖 LLM GENERATED INSIGHTS
• The dataset contains 1500 rows and 6 columns.
• Large dataset detected. Strong confidence in trends.
• Numerical features show variation. Consider correlation analysis.
• Next steps: feature scaling, outlier detection, or ML modeling.
## LLM-Powered Agent
This project includes an LLM-style reasoning agent that:
- Interprets dataset structure
- Generates human-readable insights
- Mimics ChatGPT-style data analysis
