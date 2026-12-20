# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--21_04:04:03-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **348,222 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **17** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-21 04:04:03 | Badalgama (Maha Oya) | 2.56 | 🟢 Normal | 0.000 |  |
| 2026-12-21 04:03:55 | Kithulgala (Kelani Ganga) | 1.62 | 🟢 Normal | -0.010 |  |
| 2026-12-21 04:03:17 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | -1.027 |  |
| 2026-12-21 04:03:11 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-21 04:03:00 | Glencourse (Kelani Ganga) | 9.55 | 🟢 Normal | -0.010 |  |
| 2026-12-21 04:02:33 | Ellagawa (Kalu Ganga) | 4.67 | 🟢 Normal | 0.000 |  |
| 2026-12-21 04:02:23 | Manampitiya (Mahaweli Ganga) | 2.41 | 🟢 Normal | -0.011 |  |
| 2026-12-21 04:02:12 | Hanwella (Kelani Ganga) | 1.10 | 🟢 Normal | 0.124 | 🔺 Rising |
| 2026-12-21 04:01:42 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-21 04:01:39 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-21 04:01:15 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-21 04:01:12 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | -0.010 |  |
| 2026-12-21 04:00:59 | Holombuwa (Kelani Ganga) | 0.56 | 🟢 Normal | -0.012 |  |
| 2026-12-21 04:00:46 | Moragaswewa (Deduru Oya) | 1.07 | 🟢 Normal | -0.010 |  |
| 2026-12-21 04:00:41 | Nakkala (Kumbukkan Oya) | 1.20 | 🟢 Normal | -0.012 |  |
| 2026-12-21 04:00:35 | Thalgahagoda (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-21 04:00:34 | Nawalapitiya (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-21 04:02:12 | Hanwella (Kelani Ganga) | 1.10 | 🟢 Normal | 0.124 | 🔺 Rising |
| 2026-12-21 03:02:58 | Thawalama (Gin Ganga) | 1.45 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-21 04:00:35 | Thalgahagoda (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-21 02:05:26 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.21 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 04:01:42 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-21 04:00:34 | Nawalapitiya (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-21 04:01:39 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:06:08 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:01:07 | Magura (Kalu Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:01:41 | Pitabeddara (Nilwala Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-21 04:03:11 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:10:49 | Deraniyagala (Kelani Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-21 04:02:33 | Ellagawa (Kalu Ganga) | 4.67 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:11:18 | Baddegama (Gin Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:01:40 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:08:03 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-21 04:04:03 | Badalgama (Maha Oya) | 2.56 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:07:08 | Kuda Oya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-21 04:01:15 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-21 02:13:38 | Urawa (Nilwala Ganga) | 0.93 | 🟢 Normal | -0.006 |  |
| 2026-12-21 04:00:46 | Moragaswewa (Deduru Oya) | 1.07 | 🟢 Normal | -0.010 |  |
| 2026-12-21 04:03:55 | Kithulgala (Kelani Ganga) | 1.62 | 🟢 Normal | -0.010 |  |
| 2026-12-21 04:01:12 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | -0.010 |  |
| 2026-12-21 03:00:43 | Thaldena (Mahaweli Ganga) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-12-21 04:03:00 | Glencourse (Kelani Ganga) | 9.55 | 🟢 Normal | -0.010 |  |
| 2026-12-21 04:02:23 | Manampitiya (Mahaweli Ganga) | 2.41 | 🟢 Normal | -0.011 |  |
| 2026-12-21 03:04:22 | Rathnapura (Kalu Ganga) | 1.16 | 🟢 Normal | -0.011 |  |
| 2026-12-21 04:00:41 | Nakkala (Kumbukkan Oya) | 1.20 | 🟢 Normal | -0.012 |  |
| 2026-12-21 04:00:59 | Holombuwa (Kelani Ganga) | 0.56 | 🟢 Normal | -0.012 |  |
| 2026-12-21 03:01:36 | Dunamale (Aththanagalu Oya) | 1.09 | 🟢 Normal | -0.015 |  |
| 2026-12-20 18:02:09 | Thanthirimale (Malwathu Oya) | 1.88 | 🟢 Normal | -0.021 |  |
| 2026-12-21 03:03:03 | Panadugama (Nilwala Ganga) | 3.49 | 🟢 Normal | -0.021 |  |
| 2026-12-21 01:19:17 | Putupaula (Kalu Ganga) | 0.37 | 🟢 Normal | -0.024 |  |
| 2026-12-21 03:02:08 | Padiyathalawa (Maduru Oya) | 0.98 | 🟢 Normal | -0.025 |  |
| 2026-12-21 03:00:05 | Siyambalanduwa (Heda Oya) | 0.87 | 🟢 Normal | -0.026 |  |
| 2026-12-20 18:02:10 | Weraganthota (Mahaweli Ganga) | -1.30 | 🟢 Normal | -0.040 |  |
| 2026-12-21 03:06:46 | Peradeniya (Mahaweli Ganga) | 2.10 | 🟢 Normal | -0.047 |  |
| 2026-12-21 03:12:11 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.069 |  |
| 2026-12-21 04:03:17 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | -1.027 |  |

## River Water Level Charts by Station

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)