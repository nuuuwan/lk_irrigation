# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_00:03:25-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **328,388 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Moraketiya — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Dunamale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **21** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 00:03:25 | Giriulla (Maha Oya) | 2.10 | 🟢 Normal | -0.020 |  |
| 2026-11-29 00:03:15 | Deraniyagala (Kelani Ganga) | 1.74 | 🟢 Normal | -0.170 |  |
| 2026-11-29 00:03:09 | Thanamalwila (Kirindi Oya) | 1.88 | 🟢 Normal | -0.022 |  |
| 2026-11-29 00:02:53 | Ellagawa (Kalu Ganga) | 6.29 | 🟢 Normal | -0.010 |  |
| 2026-11-29 00:02:52 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | -0.011 |  |
| 2026-11-29 00:02:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.07 | 🟡 Alert | 0.000 |  |
| 2026-11-29 00:02:35 | Manampitiya (Mahaweli Ganga) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-11-29 00:02:35 | Badalgama (Maha Oya) | 3.35 | 🟢 Normal | -0.031 |  |
| 2026-11-29 00:02:25 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | -0.040 |  |
| 2026-11-29 00:02:02 | Kuda Oya (Kirindi Oya) | 2.14 | 🟢 Normal | -0.011 |  |
| 2026-11-29 00:01:57 | Thalgahagoda (Nilwala Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:01:55 | Hanwella (Kelani Ganga) | 2.96 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:01:45 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:01:44 | Moragaswewa (Deduru Oya) | 1.76 | 🟢 Normal | -0.129 |  |
| 2026-11-29 00:01:10 | Nakkala (Kumbukkan Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:00:58 | Thawalama (Gin Ganga) | 2.87 | 🟢 Normal | 0.139 | 🔺 Rising |
| 2026-11-29 00:00:55 | Wellawaya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:00:11 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:59:42 | Peradeniya (Mahaweli Ganga) | 2.60 | 🟢 Normal | -0.025 |  |
| 2026-11-28 23:34:50 | Norwood (Kelani Ganga) | 1.01 | 🟢 Normal | -0.006 |  |
| 2026-11-28 23:25:27 | Magura (Kalu Ganga) | 3.93 | 🟢 Normal | 0.025 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-28 23:06:09 | Panadugama (Nilwala Ganga) | 5.37 | 🟡 Alert | 0.053 | 🔺 Rising |
| 2026-11-28 23:01:17 | Moraketiya (Walawe Ganga) | 3.06 | 🟡 Alert | 0.000 |  |
| 2026-11-29 00:02:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.07 | 🟡 Alert | 0.000 |  |
| 2026-11-28 23:02:33 | Dunamale (Aththanagalu Oya) | 3.79 | 🟡 Alert | -0.020 |  |
| 2026-11-28 23:08:42 | Rathnapura (Kalu Ganga) | 3.88 | 🟢 Normal | 0.485 | 🔺 Rising |
| 2026-11-29 00:00:58 | Thawalama (Gin Ganga) | 2.87 | 🟢 Normal | 0.139 | 🔺 Rising |
| 2026-11-28 23:06:56 | Pitabeddara (Nilwala Ganga) | 1.92 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-11-28 23:07:40 | Baddegama (Gin Ganga) | 2.28 | 🟢 Normal | 0.084 | 🔺 Rising |
| 2026-11-28 23:09:36 | Urawa (Nilwala Ganga) | 1.36 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-11-28 23:25:27 | Magura (Kalu Ganga) | 3.93 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-11-28 18:01:41 | Thanthirimale (Malwathu Oya) | 1.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 00:00:55 | Wellawaya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:01:10 | Nakkala (Kumbukkan Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:01:45 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:07:22 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:01:55 | Hanwella (Kelani Ganga) | 2.96 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:04:53 | Padiyathalawa (Maduru Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:02:29 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:00:11 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:07:45 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:01:57 | Thalgahagoda (Nilwala Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:34:50 | Norwood (Kelani Ganga) | 1.01 | 🟢 Normal | -0.006 |  |
| 2026-11-29 00:02:53 | Ellagawa (Kalu Ganga) | 6.29 | 🟢 Normal | -0.010 |  |
| 2026-11-29 00:02:35 | Manampitiya (Mahaweli Ganga) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-11-28 23:00:29 | Horowpothana (Yan Oya) | 2.31 | 🟢 Normal | -0.010 |  |
| 2026-11-29 00:02:52 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | -0.011 |  |
| 2026-11-29 00:02:02 | Kuda Oya (Kirindi Oya) | 2.14 | 🟢 Normal | -0.011 |  |
| 2026-11-29 00:03:25 | Giriulla (Maha Oya) | 2.10 | 🟢 Normal | -0.020 |  |
| 2026-11-28 23:08:43 | Holombuwa (Kelani Ganga) | 1.08 | 🟢 Normal | -0.021 |  |
| 2026-11-29 00:03:09 | Thanamalwila (Kirindi Oya) | 1.88 | 🟢 Normal | -0.022 |  |
| 2026-11-28 23:59:42 | Peradeniya (Mahaweli Ganga) | 2.60 | 🟢 Normal | -0.025 |  |
| 2026-11-28 18:03:25 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | -0.029 |  |
| 2026-11-28 18:03:29 | Weraganthota (Mahaweli Ganga) | -1.52 | 🟢 Normal | -0.030 |  |
| 2026-11-29 00:02:35 | Badalgama (Maha Oya) | 3.35 | 🟢 Normal | -0.031 |  |
| 2026-11-29 00:02:25 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | -0.040 |  |
| 2026-11-28 23:11:10 | Putupaula (Kalu Ganga) | 1.58 | 🟢 Normal | -0.069 |  |
| 2026-11-28 23:05:50 | Glencourse (Kelani Ganga) | 11.04 | 🟢 Normal | -0.123 |  |
| 2026-11-29 00:01:44 | Moragaswewa (Deduru Oya) | 1.76 | 🟢 Normal | -0.129 |  |
| 2026-11-29 00:03:15 | Deraniyagala (Kelani Ganga) | 1.74 | 🟢 Normal | -0.170 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)