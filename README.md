import streamlit as st
import pandas as pd
from datetime import datetime
from streamlit_gsheets import GSheetsConnection

# 🎯 ตั้งค่าหน้าจอและเปิดโหมดสำหรับมือถือ
st.set_page_config(page_title="Marketing Ticket", page_icon="📈", layout="centered")

# 🎨 Glassmorphism + โทนพาสเทล ม่วง-ฟ้า ตามเรฟสุดหรูของคุณ Gie
st.markdown("""
    <style>
    @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+Thai:wght@300;400;500;600;700&display=swap');
    * { font-family: 'Noto Sans Thai', sans-serif !important; }
    .stApp { background: linear-gradient(135deg, #F3F0FF 0%, #E0E7FF 50%, #F5F3FF 100%) !important; }
    div[data-testid="stForm"], .stDataFrame, .streamlit-expanderHeader {
        background: rgba(255, 255, 255, 0.45) !important;
        backdrop-filter: blur(12px) !important;
        -webkit-backdrop-filter: blur(12px) !important;
        border-radius: 20px !important;
        border: 1px solid rgba(255, 255, 255, 0.6) !important;
        box-shadow: 0 8px 32px 0 rgba(142, 131, 201, 0.08) !important;
        padding: 1.5rem !important;
    }
    .stTabs [data-baseweb="tab-list"] {
        gap: 8px !important; background-color: rgba(255, 255, 255, 0.3) !important; padding: 6px !important; border-radius: 14px !important;
    }
    .stTabs [data-baseweb="tab"] { border-radius: 10px !important; padding: 6px 16px !important; color: #6B7280 !important; font-weight: 500 !important; }
    .stTabs [aria-selected="true"] { background-color: rgba(255, 255, 255, 0.85) !important; color: #7C3AED !important; font-weight: 600 !important; }
    div[data-testid="stForm"] .stButton>button {
        background: linear-gradient(135deg, #A78BFA 0%, #7C3AED 100%) !important; color: white !important;
        border-radius: 14px !important; border: none !important; padding: 0.75rem 2rem !important; font-weight: 600; width: 100% !important;
    }
    .stButton>button { background-color: rgba(255, 255, 255, 0.7) !important; color: #4C1D95 !important; border-radius: 12px !important; font-weight: 600 !important; }
    .stButton>button:hover { background-color: #7C3AED !important; color: white !important; }
    input, textarea, select, .stSelectbox, div[data-baseweb="select"] { border-radius: 12px !important; }
    h1, h2, h3, h4 { color: #4338CA !important; font-weight: 700 !important; }
    </style>
""", unsafe_allow_html=True)

st.markdown("<h1 style='text-align: center; margin-bottom: 5px;'>📊 Marketing Ticket</h1>", unsafe_allow_html=True)
st.markdown("<p style='text-align: center; color: #6B7280; font-size: 15px; margin-bottom: 25px;'>ระบบส่งบรีฟงานและติดตามทิกเก็ทของแผนกมาร์เก็ตติ้ง</p>", unsafe_allow_html=True)

# 💾 🔗 ส่วนเชื่อมต่อ Google Sheets หลังบ้าน
try:
    conn = st.connection("gsheets", type=GSheetsConnection)
    df = conn.read(ttl="5m") # ดึงข้อมูลจาก Sheets ล่าสุด
except Exception as e:
    st.error("🔒 กำลังรอการเชื่อมต่อคีย์ความปลอดภัยจากคุณ Gie แป๊บหนึ่งนะค๊า (อย่าลืมทำตามสเต็ป Secrets ในคู่มือก่อนหน้า)")
    df = pd.DataFrame(columns=["Ticket ID", "ชื่องาน", "ผู้สั่งงาน (Requester)", "ผู้รับผิดชอบ (Assignee)", "ความด่วน", "รายละเอียด", "สถานะ", "กำหนดส่ง"])

marketing_team_members = [
    "👨‍💼 P'Turk (Marketing Manager)",
    "🎪 P'Tom (Event Marketing Specialist)",
    "🎨 P'Vicky (Graphic Designer)",
    "👩‍💻 Gie (Digital Marketer / Content Creator)"
]

tab1, tab2, tab3 = st.tabs(["🔮 ส่งบรีฟงานใหม่", "📋 ตารางงานแยกรายคน", "🔄 อัปเดตสถานะงาน"])

# ---------------------------------------------------------
# TAB 1: ส่งบรีฟงานใหม่ และบันทึกลง Google Sheets
# ---------------------------------------------------------
with tab1:
    st.markdown("<h3 style='font-size: 18px; margin-bottom: 10px;'>📥 กรอกข้อมูลบรีฟงานมาร์เก็ตติ้ง</h3>", unsafe_allow_html=True)
    selected_assignee = st.selectbox("🎯 มอบหมายงานให้ใครในทีมมาร์เก็ตติ้ง? (Assignee)", marketing_team_members)
    
    if not df.empty:
        current_tasks = df[(df["ผู้รับผิดชอบ (Assignee)"] == selected_assignee) & (df["สถานะ"] != "✅ เสร็จสิ้น/ดำเนินการแล้ว")]
        st.markdown(f"🔮 **เช็คคิวงานปัจจุบันในมือของ {selected_assignee.split(' ')[1]}:**")
        if not current_tasks.empty:
            st.dataframe(current_tasks[["Ticket ID", "ชื่องาน", "ความด่วน", "สถานะ"]], use_container_width=True, hide_index=True)
        else:
            st.success("🟢 คนนี้คิวว่างอยู่ สามารถส่งงานใหม่แทรกคิวได้เลยค๊า!")
            
    with st.form(key='mkt_ticket_sheets_v2', clear_on_submit=True):
        requester_info = st.text_input("👤 ชื่อผู้สั่งงาน และ แผนกของคุณ (เช่น Gie มาร์เก็ตติ้ง)")
        job_title = st.text_input("🎬 ชื่องานมาร์เก็ตติ้งที่ต้องการ")
        priority = st.selectbox("🚨 ระดับความด่วนของงาน", ["🟢 ปกติ (Normal)", "⚡ ด่วน (High)", "🔥 ด่วนที่สุด (Critical)"])
        deadline = st.date_input("📅 ต้องการงานภายในวันไหน? (Deadline)", datetime.now())
        detail = st.text_area("📝 รายละเอียดบรีฟงานโดยละเอียด")
        
        # ปรับแก้ฟังก์ชันปุ่มกดให้ถูกต้องตามมาตรฐานเรียบร้อยค่ะ
        submit_button = st.form_submit_button("ส่งตั๋วบรีฟงานเข้าสู่ระบบ 🚀")

    if submit_button:
        if requester_info and job_title and detail:
            new_id = f"MKT-{len(df) + 1:03d}"
            new_ticket = pd.DataFrame([{
                "Ticket ID": new_id, "ชื่องาน": job_title, "ผู้สั่งงาน (Requester)": requester_info,
                "ผู้รับผิดชอบ (Assignee)": selected_assignee, "ความด่วน": priority, "รายละเอียด": detail,
                "สถานะ": "📌 รอดำเนินการ", "กำหนดส่ง": str(deadline)
            }])
            
            updated_df = pd.concat([df, new_ticket], ignore_index=True)
            conn.update(data=updated_df)
            
            st.toast(f"🔔 บันทึกงานสำเร็จ! ทิกเก็ท {new_id} ไหลเข้า Google Sheet เรียบร้อยค๊า", icon="✅")
            st.success(f"🎉 ส่งบรีฟงาน {new_id} สำเร็จ! ข้อมูลจะเข้าไปอัปเดตบนหน้าชีตทันทีค่ะ")
            st.balloons() 
            st.rerun()
        else:
            st.error("❌ กรุณากรอกข้อมูลให้ครบถ้วนก่อนส่งนะคะ")

# ---------------------------------------------------------
# TAB 2: ดูตารางย้อนหลังและแยกภาระงานรายบุคคล
# ---------------------------------------------------------
with tab2:
    st.markdown("<h3 style='font-size: 18px; margin-bottom: 15px;'>📊 ตารางแยกภาระงานรายบุคคล (Individual Workload)</h3>", unsafe_allow_html=True)
    if not df.empty:
        for member in marketing_team_members:
            member_short_name = member.split(' ')[1] 
            member_tasks = df[(df["ผู้รับผิดชอบ (Assignee)"] == member) & (df["สถานะ"] != "✅ เสร็จสิ้น/ดำเนินการแล้ว")]
            
            st.markdown(f"<div style='background: rgba(255, 255, 255, 0.6); padding: 8px 14px; border-radius: 12px; font-weight: 600; color: #4338CA; margin-top: 15px; border-left: 4px solid #A78BFA;'>👤 {member}</div>", unsafe_allow_html=True)
            if not member_tasks.empty:
                st.dataframe(member_tasks[["Ticket ID", "ชื่องาน", "ผู้สั่งงาน (Requester)", "ความด่วน", "สถานะ", "กำหนดส่ง"]], use_container_width=True, hide_index=True)
            else:
                st.markdown(f"<p style='color: #94A3B8; font-size: 13px; margin-left: 15px;'>🟢 ตอนนี้ {member_short_name} ไม่มีงานค้างในระบบ</p>", unsafe_allow_html=True)
            
        st.markdown("<br><hr style='border-top: 1px solid rgba(255,255,255,0.5);'><br>", unsafe_allow_html=True)
        st.markdown("<h3 style='font-size: 18px; margin-bottom: 10px;'>📋 ประวัติตารางงานทั้งหมด (ย้อนหลังใน Google Sheets)</h3>", unsafe_allow_html=True)
        st.dataframe(df, use_container_width=True, hide_index=True)
    else:
        st.info("ไม่มีข้อมูลทิกเก็ทในระบบ")

# ---------------------------------------------------------
# TAB 3: แก้ไขและอัปเดตสเตตัส (บันทึกซ้ำลง Sheets)
# ---------------------------------------------------------
with tab3:
    st.markdown("<h3 style='font-size: 18px; margin-bottom: 15px;'>🔄 ปรับปรุงขั้นตอนความคืบหน้างาน</h3>", unsafe_allow_html=True)
    if not df.empty:
        ticket_ids = df["Ticket ID"].tolist()
        selected_id = st.selectbox("🎯 เลือก Ticket ID ที่ต้องการเปลี่ยนสถานะ", ticket_ids)
        
        mkt_status = ["📌 รอดำเนินการ", "⏳ กำลังดำเนินการ", "👀 รอตรวจ/รออนุมัติ (Pending)", "❌ ต้องแก้ไขงาน", "✅ เสร็จสิ้น/ดำเนินการแล้ว"]
        new_status = st.selectbox("🔄 เปลี่ยนสเตตัสงานเป็น", mkt_status)
        
        if st.button("บันทึกการอัปเดตสถานะ ✨"):
            df.loc[df["Ticket ID"] == selected_id, "สถานะ"] = new_status
            conn.update(data=df) 
            
            st.toast(f"🔔 อัปเดตสเตตัส {selected_id} บน Google Sheet เรียบร้อยค่ะ!", icon="🔄")
            st.success(f"👍 อัปเดตสถานะ {selected_id} เป็น '{new_status}' สำเร็จแล้วค๊า!")
            st.rerun()
