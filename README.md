# Zeng-s-
import streamlit as st
import pandas as pd
sys.path.append("./src")
from structural_stats import calculate_bridge_deterioration_rate

st.title("Bridge Asset Management Risk Prioritization Tool")

# 1. 加载资产台账（资产管理核心数据源）
df_assets = pd.read_csv("data/processed/bridge_asset_inventory.csv")

# 2. 侧边栏资产筛选（资产管理运维筛选功能）
with st.sidebar:
    st.header("Asset Filter Settings")
    min_rating = st.slider("Minimum Allowable Structural Rating", 0, 9, 4)
    max_degradation = st.slider("Max Acceptable Annual Deterioration Rate", -0.5, 0, -0.15)
    district = st.selectbox("Select Administrative District", df_assets["district"].unique())

# 3. 计算资产退化指标（全生命周期管理核心算法）
asset_lifecycle_df = calculate_bridge_deterioration_rate(
    df_assets, "survey_year", "condition_rating", "bridge_id"
)

# 4. 筛选高危待维修资产（运维优先级输出）
high_risk_assets = asset_lifecycle_df[
    (asset_lifecycle_df["latest_condition_rating"] <= min_rating)
    & (asset_lifecycle_df["annual_deterioration_rate"] <= max_degradation)
].copy()

st.subheader("High-Risk Bridge Asset List (Maintenance Priority)")
st.dataframe(high_risk_assets)

# 5. 资产管理报表导出（上报主管单位）
st.download_button(
    label="Download Risk Asset Inventory (Excel)",
    data=high_risk_assets.to_csv(index=False),
    file_name="high_risk_bridge_asset_report.csv"
)


import streamlit as st
import pandas as pd
sys.path.append("./src")
from structural_stats import calculate_bridge_deterioration_rate

st.title("Bridge Asset Management Risk Prioritization Tool")

# 1. 加载资产台账（资产管理核心数据源）
df_assets = pd.read_csv("data/processed/bridge_asset_inventory.csv")

# 2. 侧边栏资产筛选（资产管理运维筛选功能）
with st.sidebar:
    st.header("Asset Filter Settings")
    min_rating = st.slider("Minimum Allowable Structural Rating", 0, 9, 4)
    max_degradation = st.slider("Max Acceptable Annual Deterioration Rate", -0.5, 0, -0.15)
    district = st.selectbox("Select Administrative District", df_assets["district"].unique())

# 3. 计算资产退化指标（全生命周期管理核心算法）
asset_lifecycle_df = calculate_bridge_deterioration_rate(
    df_assets, "survey_year", "condition_rating", "bridge_id"
)

# 4. 筛选高危待维修资产（运维优先级输出）
high_risk_assets = asset_lifecycle_df[
    (asset_lifecycle_df["latest_condition_rating"] <= min_rating)
    & (asset_lifecycle_df["annual_deterioration_rate"] <= max_degradation)
].copy()

st.subheader("High-Risk Bridge Asset List (Maintenance Priority)")
st.dataframe(high_risk_assets)

# 5. 资产管理报表导出（上报主管单位）
st.download_button(
    label="Download Risk Asset Inventory (Excel)",
    data=high_risk_assets.to_csv(index=False),
    file_name="high_risk_bridge_asset_report.csv"
)
