# -sg-takip
İsg takip
import { useState, useMemo } from "react";

const EGITIMLER = [
  "Temel İSG Eğitimi",
  "Yangın Güvenliği",
  "İlk Yardım",
  "Kimyasal Madde Güvenliği",
  "Kişisel Koruyucu Donanım",
  "Acil Durum Prosedürleri",
  "Elektrik Güvenliği",
  "Elle Taşıma Teknikleri",
];

const BOLUMLER = ["Üretim", "Bakım", "Depo", "Kalite", "İdari"];
const SURE_AY = 12;

function ayEkle(tarihStr, ay) {
  if (!tarihStr) return null;
  const d = new Date(tarihStr);
  d.setMonth(d.getMonth() + ay);
  return d.toISOString().split("T")[0];
}

function durum(tarihStr) {
  if (!tarihStr) return "bekliyor";
  const bugun = new Date();
  const bitis = new Date(ayEkle(tarihStr, SURE_AY));
  const fark = Math.ceil((bitis - bugun) / (1000 * 60 * 60 * 24));
  if (fark < 0) return "suresi-doldu";
  if (fark <= 30) return "yaklasan";
  return "gecerli";
}

const DURUM_LABEL = { "bekliyor": "Bekliyor", "gecerli": "Geçerli", "yaklasan": "Yaklaşan", "suresi-doldu": "Süresi Doldu" };
const DURUM_COLOR = { "bekliyor": "#94a3b8", "gecerli": "#22c55e", "yaklasan": "#f59e0b", "suresi-doldu": "#ef4444" };

const initialPersonel = [
  { id: 1, ad: "Ahmet Yılmaz", bolum: "Üretim", sicil: "P-001", egitimler: { "Temel İSG Eğitimi": "2024-03-15", "Yangın Güvenliği": "2024-06-01", "İlk Yardım": "2023-08-20" } },
  { id: 2, ad: "Fatma Kaya", bolum: "Bakım", sicil: "P-002", egitimler: { "Temel İSG Eğitimi": "2025-01-10", "Elektrik Güvenliği": "2025-01-10", "Kişisel Koruyucu Donanım": "2024-11-05" } },
  { id: 3, ad: "Mehmet Demir", bolum: "Depo", sicil: "P-003", egitimler: { "Temel İSG Eğitimi": "2025-05-01", "Elle Taşıma Teknikleri": "2025-05-01" } },
  { id: 4, ad: "Ayşe Çelik", bolum: "Kalite", sicil: "P-004", egitimler: { "Temel İSG Eğitimi": "2025-11-20", "Kimyasal Madde Güvenliği": "2025-11-20", "İlk Yardım": "2025-10-15" } },
  { id: 5, ad: "Hasan Aydın", bolum: "İdari", sicil: "P-005", egitimler: { "Temel İSG Eğitimi": "2024-09-01", "Acil Durum Prosedürleri": "2025-09-01" } },
];

function topluMetniAyristir(metin) {
  const satirlar = metin.trim().split("\n").filter(s => s.trim());
  const sonuclar = [];
  const hatalar = [];
  satirlar.forEach((satir, i) => {
    const parcalar = satir.split(/[,;\t]/).map(s => s.trim());
    if (parcalar.length < 2) {
      hatalar.push(`Satır ${i + 1}: Eksik bilgi`);
      return;
    }
    const [ad, sicil, bolumRaw] = parcalar;
    if (!ad || !sicil) {
      hatalar.push(`Satır ${i + 1}: Ad ve sicil zorunlu`);
      return;
    }
    const bolum = BOLUMLER.find(b => b.toLowerCase() === (bolumRaw || "").toLowerCase()) || "Üretim";
