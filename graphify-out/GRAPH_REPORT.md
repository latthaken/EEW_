# Graph Report - code  (2026-11-08)

## Corpus Check
- 26 files · ~42,813 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 3 file(s) not represented in the graph (top: (none) 3)

## Summary
- 556 nodes · 1282 edges · 12 communities (11 shown, 1 thin omitted)
- Extraction: 98% EXTRACTED · 2% INFERRED · 0% AMBIGUOUS · INFERRED: 26 edges (avg confidence: 0.94)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `34ade1ee`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- run_intensity.py
- map_plot.py
- intensity.py
- pipeline.py
- numpy
- 4. magnitude.py — ขนาดแผ่นดินไหว
- run_travel_time.py
- 3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว
- run_magnitude.py
- magnitude.py
- signal_utils.py
- README.md

## God Nodes (most connected - your core abstractions)
1. `haversine_km()` - 36 edges
2. `locate_event()` - 22 edges
3. `phase_travel_time()` - 18 edges
4. `azimuth_deg()` - 18 edges
5. `predict_arrival()` - 18 edges
6. `detect_p_wave()` - 18 edges
7. `load_station_txt()` - 15 edges
8. `make_map()` - 14 edges
9. `geiger_locate_2layer()` - 14 edges
10. `pick_p_window()` - 14 edges

## Surprising Connections (you probably didn't know these)
- `3.11 หาความลึกแบบมีเงื่อนไข — `refine_depth`` --references--> `refine_depth()`  [INFERRED]
  EEW_formulas.md → pipeline.py
- `ลำดับการทำงาน (pipeline)` --references--> `EEWSystem`  [INFERRED]
  CLAUDE.md → eew_system.py
- `ลำดับการทำงาน (pipeline)` --references--> `make_station_mmi_map()`  [INFERRED]
  CLAUDE.md → map_plot.py
- `ลำดับการทำงาน (pipeline)` --references--> `locate_event()`  [INFERRED]
  CLAUDE.md → pipeline.py
- `ลำดับการทำงาน (pipeline)` --references--> `refine_depth()`  [INFERRED]
  CLAUDE.md → pipeline.py

## Import Cycles
- None detected.

## Communities (12 total, 1 thin omitted)

### Community 0 - "run_intensity.py"
Cohesion: 0.05
Nodes (47): การเตือนและ teleseism, _base(), build_sites(), _candidates(), compute(), correction_model(), detail_report(), _epi_html() (+39 more)

### Community 1 - "map_plot.py"
Cohesion: 0.05
Nodes (30): _add_rupture(), _circle_coords(), _finish(), _great_circle(), _kml_color(), make_mmi_map(), make_multi_station_map(), make_station_mmi_map() (+22 more)

### Community 2 - "intensity.py"
Cohesion: 0.11
Nodes (11): action_text(), distance_to_trace_km(), fault_distance_from_hypo(), ipe_allen2012(), mmi_class(), mmi_from_pgv(), mmi_slope(), _predict_core() (+3 more)

### Community 3 - "pipeline.py"
Cohesion: 0.07
Nodes (33): ข้อมูล, find_station_file(), _search_folders(), phase_name(), pick_weight(), predict_arrival(), travel_time_2layer(), _as_folder() (+25 more)

### Community 4 - "numpy"
Cohesion: 0.06
Nodes (31): check_units(), detect_sensor_type(), detect_station_type(), load_station_txt(), _parse_time(), resolve_data_path(), aic_pick(), _cfg() (+23 more)

### Community 5 - "4. magnitude.py — ขนาดแผ่นดินไหว"
Cohesion: 0.06
Nodes (35): 0. signal_utils.py — ฟังก์ชันพื้นฐาน, 1.1 Characteristic Function (Dai et al., 2023), 1.2 STA/LTA (Dai et al., 2023), 1.3 กันการ trigger บน noise burst (รถวิ่งผ่าน ประตูปิด ฯลฯ), 1.4 ปรับเวลาให้แม่นด้วย AIC (Maeda, 1985) — 2 รอบ, 1.5 คุณภาพ pick (แบบ Hypoinverse, Klein 2002), 1.6 ทิศการเคลื่อนที่แรก (First motion), 1.7 Pick คลื่น P ในหน้าต่าง (re-pick หลังรู้ตำแหน่งคร่าว ๆ) (+27 more)

### Community 6 - "run_travel_time.py"
Cohesion: 0.09
Nodes (21): make_travel_map(), analyse(), blind_zone_km(), fmt(), magnitude_ready_time(), main(), make_map(), phase_name() (+13 more)

### Community 8 - "3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว"
Cohesion: 0.08
Nodes (20): CLAUDE.md — โปรเจ็ค EEW (Earthquake Early Warning) สำหรับประเทศไทย, Graphify, graphify, การรัน, ข้อควรระวังเวลาแก้โค้ด, ค่าตั้งต้น, หลักการออกแบบ, event_dir() (+12 more)

### Community 10 - "run_magnitude.py"
Cohesion: 0.07
Nodes (34): ลำดับการทำงาน (pipeline), make_magnitude_map(), despike(), is_clipped(), observed(), city_lines(), compute(), covers() (+26 more)

### Community 12 - "magnitude.py"
Cohesion: 0.06
Nodes (25): broadband_velocity(), _butter_mag(), choose_preferred(), _clip(), _distance_factor(), magnitude_from_pd(), magnitude_from_tauc(), msbb_from_velocity() (+17 more)

### Community 14 - "signal_utils.py"
Cohesion: 0.06
Nodes (22): 3.5 Geiger's method บนผิวโลกทรงกลม + โลก 2 ชั้น (`geiger_locate_2layer`), EEWSystem, azimuthal_gap(), geiger_locate_2layer(), tcalc(), observations(), phase_travel_time(), alert_level() (+14 more)

## Knowledge Gaps
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว` connect `3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว` to `4. magnitude.py — ขนาดแผ่นดินไหว`, `signal_utils.py`?**
  _High betweenness centrality (0.145) - this node is a cross-community bridge._
- **Should `run_intensity.py` be split into smaller, more focused modules?**
  _Cohesion score 0.054612054612054615 - nodes in this community are weakly interconnected._
- **Why does `สูตรที่ใช้ในระบบ EEW (Earthquake Early Warning) — ฉบับปรับปรุง` connect `4. magnitude.py — ขนาดแผ่นดินไหว` to `3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว`?**
  _High betweenness centrality (0.121) - this node is a cross-community bridge._
- **Should `map_plot.py` be split into smaller, more focused modules?**
  _Cohesion score 0.05407925407925408 - nodes in this community are weakly interconnected._
- **Why does `geiger_locate_2layer()` connect `signal_utils.py` to `run_intensity.py`, `pipeline.py`, `numpy`?**
  _High betweenness centrality (0.102) - this node is a cross-community bridge._
- **Should `intensity.py` be split into smaller, more focused modules?**
  _Cohesion score 0.11462450592885376 - nodes in this community are weakly interconnected._
- **Should `pipeline.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06948051948051948 - nodes in this community are weakly interconnected._