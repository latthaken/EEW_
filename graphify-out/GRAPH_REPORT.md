# Graph Report - code  (2026-12-11)

## Corpus Check
- 26 files · ~41,648 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 3 file(s) not represented in the graph (top: (none) 3)

## Summary
- 561 nodes · 1293 edges · 17 communities (16 shown, 1 thin omitted)
- Extraction: 98% EXTRACTED · 2% INFERRED · 0% AMBIGUOUS · INFERRED: 27 edges (avg confidence: 0.94)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `12d67981`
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
- map_plot.py
- 3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว
- run_validation.py
- run_magnitude.py
- numpy
- magnitude.py
- station_weight
- eew_system.py
- acc_to_disp
- README.md

## God Nodes (most connected - your core abstractions)
1. `haversine_km()` - 37 edges
2. `locate_event()` - 23 edges
3. `phase_travel_time()` - 20 edges
4. `detect_p_wave()` - 18 edges
5. `azimuth_deg()` - 18 edges
6. `predict_arrival()` - 18 edges
7. `load_station_txt()` - 15 edges
8. `pick_p_window()` - 14 edges
9. `make_map()` - 14 edges
10. `geiger_locate_2layer()` - 14 edges

## Surprising Connections (you probably didn't know these)
- `3.11 หาความลึกแบบมีเงื่อนไข — `refine_depth`` --references--> `refine_depth()`  [INFERRED]
  EEW_formulas.md → pipeline.py
- `ข้อมูล` --references--> `check_time_coverage()`  [INFERRED]
  CLAUDE.md → pipeline.py
- `3.5 Geiger's method บนผิวโลกทรงกลม + โลก 2 ชั้น (`geiger_locate_2layer`)` --references--> `geiger_locate_2layer()`  [INFERRED]
  EEW_formulas.md → epicenter.py
- `ค่าตั้งต้น` --references--> `refine_depth()`  [INFERRED]
  CLAUDE.md → pipeline.py
- `ลำดับการทำงาน (pipeline)` --references--> `refine_depth()`  [INFERRED]
  CLAUDE.md → pipeline.py

## Import Cycles
- None detected.

## Communities (17 total, 1 thin omitted)

### Community 0 - "run_intensity.py"
Cohesion: 0.05
Nodes (48): การเตือนและ teleseism, make_station_mmi_map(), _base(), build_sites(), _candidates(), compute(), _correction_fit(), correction_model() (+40 more)

### Community 1 - "map_plot.py"
Cohesion: 0.07
Nodes (19): find_station_file(), _search_folders(), _great_circle(), make_multi_station_map(), _as_folder(), expand_specs(), normalize_spec(), station_files_in() (+11 more)

### Community 2 - "intensity.py"
Cohesion: 0.13
Nodes (10): action_text(), alert_level(), fault_distance_from_hypo(), ipe_allen2012(), mmi_class(), mmi_slope(), _predict_core(), predict_mmi() (+2 more)

### Community 3 - "pipeline.py"
Cohesion: 0.07
Nodes (36): azimuthal_gap(), geiger_locate_2layer(), tcalc(), observations(), phase_name(), phase_travel_time(), pick_weight(), predict_arrival() (+28 more)

### Community 4 - "numpy"
Cohesion: 0.06
Nodes (27): check_units(), detect_sensor_type(), detect_station_type(), load_station_txt(), _parse_time(), resolve_data_path(), aic_pick(), allen_cf() (+19 more)

### Community 5 - "4. magnitude.py — ขนาดแผ่นดินไหว"
Cohesion: 0.06
Nodes (35): 0. signal_utils.py — ฟังก์ชันพื้นฐาน, 1.1 Characteristic Function ของ Allen (1978), 1.2 STA/LTA, 1.3 กันการ trigger บน noise burst (รถวิ่งผ่าน ประตูปิด ฯลฯ), 1.4 ปรับเวลาให้แม่นด้วย AIC (Maeda, 1985) — 2 รอบ, 1.5 คุณภาพ pick (แบบ Hypoinverse, Klein 2002), 1.6 ทิศการเคลื่อนที่แรก (First motion), 1.7 Pick คลื่น P ในหน้าต่าง (re-pick หลังรู้ตำแหน่งคร่าว ๆ) (+27 more)

### Community 6 - "run_travel_time.py"
Cohesion: 0.17
Nodes (11): make_travel_map(), blind_zone_km(), fmt(), magnitude_ready_time(), main(), make_map(), phase_name(), report() (+3 more)

### Community 7 - "map_plot.py"
Cohesion: 0.11
Nodes (16): _add_rupture(), _circle_coords(), _finish(), _kml_color(), make_mmi_map(), _mmi_label(), mmi_level(), _new_map() (+8 more)

### Community 8 - "3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว"
Cohesion: 0.08
Nodes (22): CLAUDE.md — โปรเจ็ค EEW (Earthquake Early Warning) สำหรับประเทศไทย, Graphify, graphify, การรัน, ข้อควรระวังเวลาแก้โค้ด, ข้อมูล, ค่าตั้งต้น, หลักการออกแบบ (+14 more)

### Community 9 - "run_validation.py"
Cohesion: 0.19
Nodes (9): _add_error(), _add_lead(), _epoch(), _f(), _folder(), main(), _public_alert(), ref_mw() (+1 more)

### Community 10 - "run_magnitude.py"
Cohesion: 0.07
Nodes (35): ลำดับการทำงาน (pipeline), make_magnitude_map(), despike(), is_clipped(), observed(), city_lines(), compute(), covers() (+27 more)

### Community 11 - "numpy"
Cohesion: 0.18
Nodes (7): distance_to_trace_km(), mmi_from_pgv(), _bb_response(), broadband_velocity(), _butter_mag(), network_magnitude(), weighted_median()

### Community 12 - "magnitude.py"
Cohesion: 0.11
Nodes (12): choose_preferred(), _clip(), magnitude_from_pd(), magnitude_from_tauc(), msbb_from_velocity(), msbb_magnitude(), mw_p_magnitude(), reliability() (+4 more)

### Community 13 - "station_weight"
Cohesion: 0.17
Nodes (6): _distance_factor(), network_by_type(), _pick_factor(), _snr_factor(), station_weight(), to_mw()

### Community 14 - "eew_system.py"
Cohesion: 0.09
Nodes (14): EEWSystem, main(), azimuth_deg(), make_station_record(), _wavelet(), blind_zone_radius(), _delta_from_R(), hypocentral_distance() (+6 more)

### Community 15 - "acc_to_disp"
Cohesion: 0.25
Nodes (4): pd_value(), tau_c(), acc_to_disp(), integrate()

## Knowledge Gaps
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว` connect `3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว` to `4. magnitude.py — ขนาดแผ่นดินไหว`?**
  _High betweenness centrality (0.143) - this node is a cross-community bridge._
- **Should `run_intensity.py` be split into smaller, more focused modules?**
  _Cohesion score 0.05063291139240506 - nodes in this community are weakly interconnected._
- **Why does `สูตรที่ใช้ในระบบ EEW (Earthquake Early Warning) — ฉบับปรับปรุง` connect `4. magnitude.py — ขนาดแผ่นดินไหว` to `3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว`?**
  _High betweenness centrality (0.120) - this node is a cross-community bridge._
- **Should `map_plot.py` be split into smaller, more focused modules?**
  _Cohesion score 0.07171717171717172 - nodes in this community are weakly interconnected._
- **Why does `geiger_locate_2layer()` connect `pipeline.py` to `run_intensity.py`, `numpy`, `3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว`, `numpy`, `eew_system.py`?**
  _High betweenness centrality (0.099) - this node is a cross-community bridge._
- **Should `intensity.py` be split into smaller, more focused modules?**
  _Cohesion score 0.12857142857142856 - nodes in this community are weakly interconnected._
- **Should `pipeline.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06845238095238096 - nodes in this community are weakly interconnected._