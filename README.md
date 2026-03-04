<div align="center">

<img src="logo.svg" width="128" height="128" alt="SA-Smell Logo">

<br>
<br>

# 💩 SA-Smell

### 今日闻屎 — 记录排便·守护肠胃 | Poop Tracker & Gut Health

<br>

![Tauri](https://img.shields.io/badge/Tauri_v2-24C8D8?style=for-the-badge&logo=tauri&logoColor=white)
![SolidJS](https://img.shields.io/badge/SolidJS-2C4F7C?style=for-the-badge&logo=solid&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)

<br>

[![下载 Download](https://img.shields.io/badge/📥_查看详情_&_下载-00B894?style=for-the-badge)](https://github.com/spark-apex/smell)
[![Star](https://img.shields.io/github/stars/spark-apex/smell?style=for-the-badge&label=⭐%20Star&color=yellow)](https://github.com/spark-apex/smell)

<br>

</div>

---

<br>

## <img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/cn.svg" width="20"> 中文

### 产品简介

**SA-Smell（今日闻屎）** 是一款记录排便习惯、守护肠胃健康的趣味 APP。通过每日打卡记录排便时间、形态（Bristol 分级）、颜色等数据，智能分析肠胃健康趋势。内置"蹲坑地图"功能，基于天地图 API 和 PostGIS 空间查询，帮你快速找到附近优质厕所。还有"蹲坑日记"社交功能，匿名分享你的如厕体验，与网友互动交流。

### ✨ 核心功能

<table>
<tr><th>功能</th><th>描述</th></tr>
<tr><td>📊 **排便打卡**</td><td>记录时间、形态（Bristol 1-7 分级）、颜色、时长、感受，生成健康趋势图</td></tr>
<tr><td>🗺️ **蹲坑地图**</td><td>基于天地图 API，附近厕所实时搜索、评分、导航，用户可添加新厕所</td></tr>
<tr><td>📔 **蹲坑日记**</td><td>匿名社交广场，分享如厕体验，点赞、评论，系统自动生成趣味匿名昵称</td></tr>
<tr><td>🏆 **成就系统**</td><td>连续打卡奖章、早起/深夜挑战、健康达人等趣味成就</td></tr>
<tr><td>📈 **健康分析**</td><td>每周/月报表，异常检测提醒，肠胃健康评分</td></tr>
<tr><td>🔊 **氛围音效**</td><td>Web Audio API 实时合成环境音，让如厕时光更有氛围</td></tr>
<tr><td>💬 **实时聊天**</td><td>WebSocket 实时匿名蹲坑聊天室</td></tr>
</table>

### 🎯 使用场景

- **日常健康管理**：养成每日记录排便的习惯，及早发现肠胃异常
- **旅游出差**：一键查找附近公共厕所，查看评分和评价
- **社交娱乐**：在蹲坑日记广场分享趣事，收获匿名点赞
- **健康追踪**：长期数据积累，生成肠胃健康报告

### 🛠️ 技术架构

- **前端**: SolidJS + TypeScript + UnoCSS（三端共用）
- **后端**: Rust + Axum + SQLx
- **数据库**: PostgreSQL + PostGIS（空间查询）
- **桌面端**: Tauri v2（Windows）
- **移动端**: Capacitor（Android）+ 微信/抖音小程序（uni-app）
- **地图**: 天地图 API

### 📦 系统要求

- Windows 10 / 11（64位）或 Android 8.0+
- 内存 ≥ 2GB
- 需要网络连接

<br>

---

<br>

## <img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/us.svg" width="20"> English

### About

**SA-Smell** is a fun health tracking app for recording bowel habits and monitoring gut health. Track daily bowel movements (Bristol scale, color, duration), analyze health trends, find nearby restrooms on an interactive map, and share experiences anonymously in the social feed.

### Key Features

- **Daily Tracking** — Log bowel movements with Bristol scale (1-7), color, duration, and mood
- **Restroom Map** — Find and rate nearby restrooms with real-time geo search
- **Social Feed** — Anonymous "Toilet Diary" with auto-generated fun usernames
- **Achievement System** — Streak badges, early bird challenges, health guru awards
- **Health Reports** — Weekly/monthly analysis with anomaly detection
- **Ambient Sounds** — Web Audio API synthesized BGM for a relaxing experience
- **Live Chat** — WebSocket-powered anonymous restroom chat rooms

### Tech Stack

- **Frontend**: SolidJS + TypeScript + UnoCSS
- **Backend**: Rust + Axum + PostgreSQL + PostGIS
- **Desktop**: Tauri v2 (Windows) | **Mobile**: Capacitor (Android) + Mini Programs
- **Map**: TianDiTu API

<br>

---

<br>

## <img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/jp.svg" width="20"> 日本語

**SA-Smell** は、排便習慣を記録して腸の健康を守る楽しいアプリです。Bristol スケールに基づく便の形態や色の記録、健康トレンド分析、近くのトイレ検索マップ、匿名ソーシャルフィードを搭載。

**主な機能**: 毎日の排便記録、近くのトイレマップ、匿名トイレ日記、実績システム、健康レポート

**技術スタック**: Tauri v2 + SolidJS + Rust + PostgreSQL | Windows + Android

**キーワード**: 排便記録、腸活、トイレマップ、健康管理、便通チェック

<br>

---

<br>

## <img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/kr.svg" width="20"> 한국어

**SA-Smell**은 배변 습관을 기록하고 장 건강을 지키는 재미있는 앱입니다. Bristol 척도 기반 배변 기록, 건강 트렌드 분석, 주변 화장실 검색 지도, 익명 소셜 피드를 제공합니다.

**주요 기능**: 매일 배변 기록, 주변 화장실 지도, 익명 화장실 일기, 업적 시스템, 건강 보고서

**기술 스택**: Tauri v2 + SolidJS + Rust + PostgreSQL | Windows + Android

**키워드**: 배변 기록, 장 건강, 화장실 지도, 건강 관리, 변비 추적

<br>

---

<br>

## <img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/es.svg" width="20"> Español

**SA-Smell** es una aplicación divertida para registrar hábitos intestinales y monitorear la salud digestiva. Registro diario con escala Bristol, mapa de baños cercanos, diario social anónimo y análisis de tendencias de salud.

**Características**: Registro diario, mapa de baños, diario social anónimo, sistema de logros, informes de salud.

**Stack técnico**: Tauri v2 + SolidJS + Rust + PostgreSQL | Windows + Android

**Palabras clave**: registro intestinal, salud digestiva, mapa de baños, seguimiento de salud

<br>

---

<br>

## <img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/br.svg" width="20"> Português

**SA-Smell** é um aplicativo divertido para registrar hábitos intestinais e monitorar a saúde digestiva. Registro diário com escala Bristol, mapa de banheiros próximos, diário social anônimo e análise de tendências de saúde.

**Recursos**: Registro diário, mapa de banheiros, diário social anônimo, sistema de conquistas, relatórios de saúde.

**Stack técnico**: Tauri v2 + SolidJS + Rust + PostgreSQL | Windows + Android

**Palavras-chave**: registro intestinal, saúde digestiva, mapa de banheiros, rastreamento de saúde

<br>

---

<br>

## <img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/ru.svg" width="20"> Русский

**SA-Smell** — забавное приложение для записи кишечных привычек и мониторинга здоровья пищеварения. Ежедневный учёт по шкале Бристоля, карта ближайших туалетов, анонимный социальный дневник и анализ тенденций здоровья.

**Возможности**: Ежедневная запись, карта туалетов, анонимный дневник, система достижений, отчёты о здоровье.

**Стек технологий**: Tauri v2 + SolidJS + Rust + PostgreSQL | Windows + Android

**Ключевые слова**: запись стула, здоровье кишечника, карта туалетов, отслеживание здоровья

<br>

---

<br>

## <img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/fr.svg" width="20"> Français

**SA-Smell** est une application amusante pour enregistrer les habitudes intestinales et surveiller la santé digestive. Suivi quotidien avec l'échelle de Bristol, carte des toilettes à proximité, journal social anonyme et analyse des tendances de santé.

**Fonctionnalités**: Suivi quotidien, carte des toilettes, journal anonyme, système de succès, rapports de santé.

**Stack technique**: Tauri v2 + SolidJS + Rust + PostgreSQL | Windows + Android

**Mots-clés**: suivi intestinal, santé digestive, carte des toilettes, suivi de santé

<br>

---

<br>

## <img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/de.svg" width="20"> Deutsch

**SA-Smell** ist eine unterhaltsame App zur Aufzeichnung von Stuhlgangsgewohnheiten und Überwachung der Darmgesundheit. Tägliche Erfassung mit Bristol-Skala, Toilettenkarte, anonymes Sozialtagebuch und Gesundheitstrendanalyse.

**Funktionen**: Tägliche Erfassung, Toilettenkarte, anonymes Tagebuch, Erfolgssystem, Gesundheitsberichte.

**Tech-Stack**: Tauri v2 + SolidJS + Rust + PostgreSQL | Windows + Android

**Schlüsselwörter**: Stuhlgang-Tracking, Darmgesundheit, Toilettenkarte, Gesundheitsüberwachung

<br>

---

<br>

<h2 dir="ltr"><img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/sa.svg" width="20"> العربية</h2>

<p dir="ltr">**SA-Smell** تطبيق ممتع لتسجيل عادات الأمعاء ومراقبة صحة الجهاز الهضمي. تسجيل يومي بمقياس بريستول، خريطة الحمامات القريبة، يوميات اجتماعية مجهولة وتحليل اتجاهات الصحة.</p>

**الميزات**: تسجيل يومي، خريطة حمامات، يوميات مجهولة، نظام إنجازات، تقارير صحية.

**التقنيات**: Tauri v2 + SolidJS + Rust + PostgreSQL | Windows + Android

**الكلمات المفتاحية**: تتبع الأمعاء، صحة الجهاز الهضمي، خريطة حمامات، تتبع صحي

<br>

---

<br>

<div align="center">

<img src="https://raw.githubusercontent.com/spark-apex/.github/main/assets/logo.png" width="48" alt="星火极点">

<br>

**星火极点 · Spark Apex**

<sub>星火燎原 · 极致不凡</sub>

<br>

[![查看全部产品](https://img.shields.io/badge/查看全部产品-spark--apex-181717?style=flat-square&logo=github)](https://github.com/spark-apex)

<br>

<sub>© 2026 星火极点 (Spark Apex). All rights reserved.</sub>

<br>
<br>

</div>
