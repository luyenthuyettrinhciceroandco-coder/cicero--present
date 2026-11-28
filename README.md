
/* ==========================================
   CICERO&CO - FIX PHÒNG LUYỆN NGÔN NGỮ CƠ THỂ
   FULL MÀN HÌNH - KHÔNG CHỒNG CHỮ
========================================== */

/* Khung camera và hướng dẫn */
.practice-layout {
    display: grid !important;
    grid-template-columns: minmax(0, 1.15fr) minmax(320px, 0.85fr) !important;
    gap: 20px !important;
    width: 100% !important;
    align-items: start !important;
}

.practice-layout > .studio-card {
    min-width: 0 !important;
    width: 100% !important;
    box-sizing: border-box !important;
}

/* SỬA KHUNG HƯỚNG DẪN */
.practice-layout > .studio-card:nth-child(2) {
    display: flex !important;
    flex-direction: column !important;
    align-items: stretch !important;
    justify-content: flex-start !important;
    gap: 14px !important;
    width: 100% !important;
    min-width: 0 !important;
    padding: 20px !important;
    box-sizing: border-box !important;
}

/* Tiêu đề hướng dẫn */
.practice-layout > .studio-card:nth-child(2) .studio-head {
    display: flex !important;
    flex-direction: row !important;
    align-items: center !important;
    gap: 12px !important;
    width: 100% !important;
    min-width: 0 !important;
    margin: 0 !important;
}

.practice-layout > .studio-card:nth-child(2) .studio-head > div:last-child {
    flex: 1 !important;
    min-width: 0 !important;
}

.practice-layout > .studio-card:nth-child(2) h2 {
    font-size: clamp(20px, 2vw, 28px) !important;
    line-height: 1.35 !important;
    white-space: normal !important;
    overflow-wrap: break-word !important;
}

/* Khung minh họa bàn tay */
#bodyHandGuide {
    display: grid !important;
    grid-template-columns: 90px minmax(0, 1fr) !important;
    grid-template-rows: auto auto !important;
    align-items: center !important;
    justify-content: stretch !important;
    justify-items: start !important;
    gap: 8px 14px !important;

    width: 100% !important;
    min-width: 0 !important;
    min-height: 135px !important;
    height: auto !important;

    padding: 15px !important;
    box-sizing: border-box !important;
    overflow: visible !important;
}

/* Hình bàn tay */
#bodyHandGuide svg {
    grid-column: 1 !important;
    grid-row: 1 / 3 !important;
    width: 82px !important;
    height: 82px !important;
    max-width: 100% !important;
    display: block !important;
}

/* Tên động tác */
#bodyStepTitle {
    grid-column: 2 !important;
    grid-row: 1 !important;
    display: block !important;
    width: 100% !important;
    min-width: 0 !important;
    text-align: left !important;
    line-height: 1.5 !important;
    white-space: normal !important;
    overflow-wrap: break-word !important;
    word-break: normal !important;
    margin: 0 !important;
}

/* Mô tả động tác */
#bodyStepDesc {
    grid-column: 2 !important;
    grid-row: 2 !important;
    display: block !important;
    width: 100% !important;
    min-width: 0 !important;
    text-align: left !important;
    line-height: 1.6 !important;
    white-space: normal !important;
    overflow-wrap: break-word !important;
    word-break: normal !important;
    margin: 0 !important;
}

/* Phần nhắc nhở */
#bodyStepTip {
    display: block !important;
    width: 100% !important;
    min-width: 0 !important;
    line-height: 1.65 !important;
    white-space: normal !important;
    overflow-wrap: break-word !important;
    margin: 0 !important;
}

/* Hai nút điều khiển */
.practice-layout > .studio-card:nth-child(2) .session-controls {
    display: flex !important;
    flex-direction: row !important;
    flex-wrap: wrap !important;
    gap: 12px !important;
    width: 100% !important;
}

#bodyPrev,
#bodyNext {
    flex: 1 1 120px !important;
    min-width: 0 !important;
    max-width: 100% !important;
    white-space: normal !important;
    overflow-wrap: break-word !important;
    line-height: 1.4 !important;
}

/* Số thứ tự động tác */
#bodyStepCount {
    display: block !important;
    width: 100% !important;
    min-width: 0 !important;
    line-height: 1.5 !important;
}

/* Tablet */
@media (max-width: 950px) {
    .practice-layout {
        grid-template-columns: minmax(0, 1fr) !important;
    }
}

/* Điện thoại */
@media (max-width: 600px) {
    .practice-layout {
        grid-template-columns: minmax(0, 1fr) !important;
        gap: 14px !important;
    }

    .practice-layout > .studio-card:nth-child(2) {
        padding: 14px !important;
    }

    #bodyHandGuide {
        grid-template-columns: 65px minmax(0, 1fr) !important;
        gap: 8px !important;
        padding: 12px !important;
        min-height: 115px !important;
    }

    #bodyHandGuide svg {
        width: 58px !important;
        height: 58px !important;
    }

    #bodyPrev,
    #bodyNext {
        flex: 1 1 100% !important;
    }
}
