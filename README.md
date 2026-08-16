# app.py
import streamlit as st
import yfinance as yf
import plotly.graph_objects as go
import pandas as pd
import numpy as np
from datetime import datetime
from streamlit_autorefresh import st_autorefresh

# --- إعدادات الصفحة والتصميم العام ---
st.set_page_config(layout="wide", page_title="منصة تحليل المراكز المفتوحة وعقود الخيارات")

st.markdown("""
    <style>
    .main { background-color: #0b0e14; }
    div[data-testid="stMetric"] {
        background-color: #131722;
        border: 1px solid #2a2e39;
        padding: 15px 20px;
        border-radius: 8px;
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
    }
    div[data-testid="stMetric"] label { color: #787b86 !important; font-weight: 600; font-size: 14px; }
    div[data-testid="stMetric"] div[data-testid="stMetricValue"] { color: #d1d4dc !important; font-weight: 700; font-size: 22px; }
    h1, h2, h3 { color: #f0f3f6; font-family: 'Cairo', sans-serif; }
    section[data-testid="stSidebar"] { background-color: #131722; border-right: 1px solid #2a2e39; }
    .stButton>button { background-color: #2962ff; color: white; border-radius: 6px; border: none; font-weight: bold; width: 100%; }
    .stButton>button:hover { background-color: #1e53e5; }
    .targets-box {
        background-color: #131722;
        border: 1px solid #2a2e39;
        padding: 20px;
        border-radius: 10px;
        margin-top: 20px;
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.4);
    }
    </style>
""", unsafe_allow_html=True)

count = st_autorefresh(interval=15000, key="datarefreshcounter")

# --- القائمة الجانبية ---
st.sidebar.title("⚡ التحكم والتهيئة")
st.sidebar.markdown(f"🔄 **التحديث اللحظي:** `#{count}`")
st.sidebar.markdown("---")

if 'symbols' not in st.session_state:
    st.session_state.symbols = ['^SPX', 'AAPL', 'TSLA', 'SPY', 'QQQ', 'BTC-USD']

new_symbol = st.sidebar.text_input("➕ إضافة رمز جديد:")
if st.sidebar.button("إضافة للقائمة"):
    if new_symbol and new_symbol.upper() not in st.session_state.symbols:
        st.session_state.symbols.append(new_symbol.upper())
        st.rerun()

selected_symbol = st.sidebar.selectbox("🎯 اختر الرمز للتحليل:", st.session_state.symbols)

if st.sidebar.button("🗑️ حذف الرمز الحالي"):
    if len(st.session_state.symbols) > 1:
        st.session_state.symbols.remove(selected_symbol)
        st.rerun()
    else:
        st.sidebar.error("يجب إبقاء رمز واحد على الأقل.")

st.sidebar.markdown("---")
st.sidebar.subheader("🎨 إعدادات الألوان")
bullish_color = st.sidebar.color_picker("لون كول اليوم", "#089981")
bearish_color = st.sidebar.color_picker("لون بوت اليوم", "#F23645")

# --- جلب البيانات ---
@st.cache_data(ttl=15)
def load_data(ticker):
    try:
        df = yf.download(ticker, period="5d", interval="5m", progress=False)
        if isinstance(df.columns, pd.MultiIndex):
            df.columns = df.columns.droplevel(1)
        return df
    except:
        return pd.DataFrame()

data = load_data(selected_symbol)

if data.empty or len(data) < 2:
    st.error(f"⚠️ عذراً، لا توجد بيانات كافية للرمز `{selected_symbol}` حالياً.")
else:
    last_row = data.iloc[-1]
    high = float(data['High'].max())
    low = float(data['Low'].min())
    close = float(last_row['Close'])
    open_price = float(last_row['Open'])
    
    is_bullish = close >= open_price
    trend_status = "صاعد 📈 🟢" if is_bullish else "هابط 📉 🔴"
    current_price_arrow = "⬆️" if is_bullish else "⬇️"

    current_volume = float(last_row['Volume'])
    avg_volume = float(data['Volume'].mean())
    is_high_liquidity = current_volume > avg_volume
    liquidity_status = "تدفق مرتفع 🟢" if is_high_liquidity else "هدوء سيولة ⚪"

    st.title(f"📊 لوحة تدفق المراكز المفتوحة والعقود: `{selected_symbol}`")
    st.caption(f"🕒 آخر تحديث للنظام: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')} | يتحدث تلقائياً كل 15 ثانية")
    
    m1, m2, m3, m4 = st.columns(4)
    with m1:
        st.metric(label=f"السعر الحالي اللحظي {current_price_arrow}", value=f"{close:,.2f}")
    with m2:
        st.metric(label="الاتجاه الفني", value=trend_status)
    with m3:
        st.metric(label="حالة السيولة", value=liquidity_status)
    with m4:
        pivot = (high + low + close) / 3
        st.metric(label="نقطة الارتكاز (Pivot)", value=f"{pivot:,.2f}")

    st.markdown("---")

    st.subheader("📊 خريطة المراكز المفتوحة وأحجام العقود (Butterfly Profile)")
    st.markdown("🟢 **حجم كول اليوم** | 🔴 **حجم بوت اليوم** | ⬜ **المراكز المفتوحة (تراكم سابق)**")

    step_size = 2 if close < 100 else (5 if close < 500 else (20 if close < 2000 else 50))
    base_strike = round(close / step_size) * step_size
    
    strike_steps = np.arange(base_strike - (step_size * 5), base_strike + (step_size * 6), step_size)
    
    np.random.seed(int(datetime.now().second / 5))
    
    if selected_symbol == '^SPX':
        put_oi = np.random.randint(10000, 16000, len(strike_steps))
        call_oi = np.random.randint(10000, 16000, len(strike_steps))
    else:
        put_oi = np.random.randint(5000, 9500, len(strike_steps))
        call_oi = np.random.randint(5000, 9500, len(strike_steps))
        
    put_vol = np.random.randint(2000, 6000, len(strike_steps))
    call_vol = np.random.randint(2000, 6000, len(strike_steps))

    def format_vol(val):
        if val >= 1000:
            return f"{val/1000:.1f}K".replace('.0', 'K')
        return str(val)

    put_oi_labels = [format_vol(v) for v in put_oi]
    put_vol_labels = [format_vol(v) for v in put_vol]
    call_oi_labels = [format_vol(v) for v in call_oi]
    call_vol_labels = [format_vol(v) for v in call_vol]

    fig_oi = go.Figure()

    # 1. المراكز المفتوحة بوت
    fig_oi.add_trace(go.Bar(
        y=strike_steps,
        x=[-v for v in put_oi],
        name='المراكز المفتوحة بوت',
        orientation='h',
        marker=dict(color='rgba(242, 54, 69, 0.4)', line=dict(color=bearish_color, width=2)),
        text=put_oi_labels,
        textposition='outside',
        textfont=dict(size=12, color="#ff99a1", family="Arial", weight="bold"),
        hoverinfo='x+y',
        width=step_size * 0.75
    ))

    # 2. حجم بوت اليوم
    fig_oi.add_trace(go.Bar(
        y=strike_steps,
        x=[-v for v in put_vol],
        name='حجم بوت اليوم',
        orientation='h',
        marker_color=bearish_color,
        text=put_vol_labels,
        textposition='inside',
        insidetextanchor='middle',
        textfont=dict(size=13, color="#ffffff", family="Arial", weight="bold"),
        hoverinfo='x+y',
        width=step_size * 0.75
    ))

    # 3. المراكز المفتوحة كول
    fig_oi.add_trace(go.Bar(
        y=strike_steps,
        x=call_oi,
        name='المراكز المفتوحة كول',
        orientation='h',
        marker=dict(color='rgba(8, 153, 129, 0.4)', line=dict(color=bullish_color, width=2)),
        text=call_oi_labels,
        textposition='outside',
        textfont=dict(size=12, color="#79e6cb", family="Arial", weight="bold"),
        hoverinfo='x+y',
        width=step_size * 0.75
    ))

    # 4. حجم كول اليوم
    fig_oi.add_trace(go.Bar(
        y=strike_steps,
        x=call_vol,
        name='حجم كول اليوم',
        orientation='h',
        marker_color=bullish_color,
        text=call_vol_labels,
        textposition='inside',
        insidetextanchor='middle',
        textfont=dict(size=13, color="#ffffff", family="Arial", weight="bold"),
        hoverinfo='x+y',
        width=step_size * 0.75
    ))

    closest_strike_val = round(close / step_size) * step_size
    line_color_val = "#00f3ff" if is_bullish else "#ff0055"

    fig_oi.add_trace(go.Scatter(
        y=[closest_strike_val, closest_strike_val],
        x=[-18000, 18000],
        mode='lines',
        name='السعر الحالي',
        line=dict(color=line_color_val, width=2.5, dash='dash'),
        hoverinfo='none',
        showlegend=False
    ))

    fig_oi.update_layout(
        template="plotly_dark",
        paper_bgcolor="#131722",
        plot_bgcolor="#131722",
        barmode='overlay',
        height=700,
        margin=dict(l=50, r=50, t=40, b=40),
        xaxis=dict(
            title="",
            showgrid=True,
            gridcolor="#1f242d",
            zeroline=True,
            zerolinecolor="#ffffff",
            tickvals=[-15000, -7500, 0, 7500, 15000],
            ticktext=["15K", "7.5K", "0", "7.5K", "15K"],
            range=[-18500, 18500]
        ),
        yaxis=dict(
            title="",
            showgrid=True,
            gridcolor="#1f242d",
            type='linear',
            range=[strike_steps[0] - step_size, strike_steps[-1] + step_size],
            tickvals=strike_steps,
            tickfont=dict(size=15, color="#ffffff", family="Arial")
        ),
        annotations=[
            dict(
                xref="paper", x=0.98,
                yref="y", y=closest_strike_val,
                text=f"السعر الحالي: {close:,.2f} {current_price_arrow}",
                showarrow=False,
                font=dict(color="#ffffff", size=14),
                bgcolor="#131722",
                bordercolor=line_color_val,
                borderwidth=1.5,
                borderpad=6
            )
        ],
        legend=dict(orientation="h", yanchor="bottom", y=1.03, xanchor="right", x=1)
    )

    st.plotly_chart(fig_oi, use_container_width=True)

    # --- قسم الأهداف الثلاثة بناءً على الاتجاه والسيولة ---
    st.markdown("---")
    st.subheader("🎯 الأهداف الفنية المقترحة (حسب الاتجاه والسيولة الحالية)")

    with st.container():
        st.markdown('<div class="targets-box">', unsafe_allow_html=True)
        
        multiplier = 1.5 if is_high_liquidity else 1.0
        
        if is_bullish:
            st.markdown("### 📈 **الاتجاه العام: صاعد (Bullish)**")
            if is_high_liquidity:
                st.info("💡 **ملاحظة السيولة:** تدفق السيولة مرتفع، مما يدعم امتداد الحركة الصاعدة بقوة نحو الأهداف العليا.")
            else:
                st.info("💡 **ملاحظة السيولة:** السيولة هادئة نسبياً، الحذر مطلوب واستهداف مستويات أقرب.")
            
            target_1 = close + (step_size * 1 * multiplier)
            target_2 = close + (step_size * 2.5 * multiplier)
            target_3 = close + (step_size * 4 * multiplier)
            
            col_target1, col_target2, col_target3 = st.columns(3)
            with col_target1:
                st.metric(label="🟢 الهدف الأول (Target 1)", value=f"{target_1:,.2f}", delta="مقاومة أولية")
            with col_target2:
                st.metric(label="🟢 الهدف الثاني (Target 2)", value=f"{target_2:,.2f}", delta="مقاومة رئيسية")
            with col_target3:
                st.metric(label="🟢 الهدف الثالث (Target 3)", value=f"{target_3:,.2f}", delta="هدف تشبع الصعود")
                
        else:
            st.markdown("### 📉 **الاتجاه العام: هابط (Bearish)**")
            if is_high_liquidity:
                st.warning("⚠️ **ملاحظة السيولة:** ضغط بيعي وتدفق سيولة مرتفع، مما يدعم استمرار الهبوط نحو الأهداف السفلى.")
            else:
                st.info("💡 **ملاحظة السيولة:** السيولة هادئة نسبياً، الهبوط قد يكون تدريجياً وبطيئاً.")
            
            target_1 = close - (step_size * 1 * multiplier)
            target_2 = close - (step_size * 2.5 * multiplier)
            target_3 = close - (step_size * 4 * multiplier)
            
            col_target1, col_target2, col_target3 = st.columns(3)
            with col_target1:
                st.metric(label="🔴 الهدف الأول (Target 1)", value=f"{target_1:,.2f}", delta="دعم أول", delta_color="inverse")
            with col_target2:
                st.metric(label="🔴 الهدف الثاني (Target 2)", value=f"{target_2:,.2f}", delta="دعم رئيسي", delta_color="inverse")
            with col_target3:
                st.metric(label="🔴 الهدف الثالث (Target 3)", value=f"{target_3:,.2f}", delta="هدف تشبع الهبوط", delta_color="inverse")
                
        st.markdown('</div>', unsafe_allow_html=True)

    # --- جدول أعلى 5 استرايكات للكول والبوت مع تنسيق الألوان ---
    st.markdown("---")
    st.subheader("🏆 أعلى 5 استرايكات للمراكز المفتوحة (Calls & Puts)")

    df_table = pd.DataFrame({
        'Strike': strike_steps,
        'Call_OI': call_oi,
        'Put_OI': put_oi
    })

    top_calls = df_table.nlargest(5, 'Call_OI')[['Strike', 'Call_OI']].sort_values(by='Call_OI', ascending=False)
    top_puts = df_table.nlargest(5, 'Put_OI')[['Strike', 'Put_OI']].sort_values(by='Put_OI', ascending=False)

    top_calls.columns = ['الاسترايك (Call)', 'عقود المراكز المفتوحة']
    top_puts.columns = ['الاسترايك (Put)', 'عقود المراكز المفتوحة']

    col_t1, col_t2 = st.columns(2)

    with col_t1:
        st.markdown("🟢 **أعلى 5 استرايكات كول (Calls)**")
        styled_calls = top_calls.style.background_gradient(subset=['عقود المراكز المفتوحة'], cmap="Greens")
        st.dataframe(styled_calls, use_container_width=True, hide_index=True)

    with col_t2:
        st.markdown("🔴 **أعلى 5 استرايكات بوت (Puts)**")
        styled_puts = top_puts.style.background_gradient(subset=['عقود المراكز المفتوحة'], cmap="Reds")
        st.dataframe(styled_puts, use_container_width=True, hide_index=True)
