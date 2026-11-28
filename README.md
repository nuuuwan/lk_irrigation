# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_04:30:01-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **328,542 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Moraketiya — Alert; 🟡 Dunamale — Alert; 🟡 Kalawellawa (Millakanda) — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 04:30:01 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-11-29 04:21:44 | Putupaula (Kalu Ganga) | 1.30 | 🟢 Normal | -0.075 |  |
| 2026-11-29 04:18:47 | Deraniyagala (Kelani Ganga) | 1.14 | 🟢 Normal | -0.058 |  |
| 2026-11-29 04:17:30 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | -0.109 |  |
| 2026-11-29 04:14:36 | Rathnapura (Kalu Ganga) | 4.49 | 🟢 Normal | -0.017 |  |
| 2026-11-29 04:11:36 | Thanamalwila (Kirindi Oya) | 1.84 | 🟢 Normal | -108.000 |  |
| 2026-11-29 04:11:35 | Thanamalwila (Kirindi Oya) | 1.87 | 🟢 Normal | -108.000 |  |
| 2026-11-29 04:09:03 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-11-29 04:08:30 | Nagalagam Street (Kelani Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-11-29 04:07:58 | Thawalama (Gin Ganga) | 2.72 | 🟢 Normal | -0.167 |  |
| 2026-11-29 04:06:29 | Holombuwa (Kelani Ganga) | 1.02 | 🟢 Normal | -0.109 |  |
| 2026-11-29 04:05:52 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-11-29 04:05:34 | Dunamale (Aththanagalu Oya) | 3.66 | 🟡 Alert | 0.000 |  |
| 2026-11-29 04:04:05 | Nawalapitiya (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-11-29 04:03:49 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-11-29 04:03:48 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | -288.000 |  |
| 2026-11-29 04:03:47 | Peradeniya (Mahaweli Ganga) | 2.48 | 🟢 Normal | -288.000 |  |
| 2026-11-29 04:03:22 | Baddegama (Gin Ganga) | 2.61 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-11-29 04:03:15 | Glencourse (Kelani Ganga) | 11.23 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 04:03:04 | Norwood (Kelani Ganga) | 0.96 | 🟢 Normal | -0.011 |  |
| 2026-11-29 04:03:00 | Hanwella (Kelani Ganga) | 2.93 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 04:02:48 | Giriulla (Maha Oya) | 1.97 | 🟢 Normal | 0.000 |  |
| 2026-11-29 04:02:46 | Horowpothana (Yan Oya) | 2.26 | 🟢 Normal | -1.241 |  |
| 2026-11-29 04:02:26 | Padiyathalawa (Maduru Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-11-29 04:02:20 | Badalgama (Maha Oya) | 3.25 | 🟢 Normal | -0.021 |  |
| 2026-11-29 04:02:17 | Horowpothana (Yan Oya) | 2.27 | 🟢 Normal | -1.241 |  |
| 2026-11-29 04:02:08 | Pitabeddara (Nilwala Ganga) | 2.02 | 🟢 Normal | -0.080 |  |
| 2026-11-29 04:01:55 | Thaldena (Mahaweli Ganga) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-11-29 04:01:16 | Moragaswewa (Deduru Oya) | 1.52 | 🟢 Normal | -0.070 |  |
| 2026-11-29 04:01:09 | Nakkala (Kumbukkan Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-11-29 04:01:06 | Ellagawa (Kalu Ganga) | 6.51 | 🟢 Normal | 0.133 | 🔺 Rising |
| 2026-11-29 04:00:59 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.06 | 🟡 Alert | 0.000 |  |
| 2026-11-29 04:00:51 | Wellawaya (Kirindi Oya) | 1.52 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 04:00:32 | Manampitiya (Mahaweli Ganga) | 1.63 | 🟢 Normal | -0.022 |  |
| 2026-11-29 04:00:23 | Moraketiya (Walawe Ganga) | 3.10 | 🟡 Alert | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 03:34:31 | Panadugama (Nilwala Ganga) | 5.46 | 🟡 Alert | 0.007 | 🔺 Rising |
| 2026-11-29 04:00:23 | Moraketiya (Walawe Ganga) | 3.10 | 🟡 Alert | 0.000 |  |
| 2026-11-29 04:05:34 | Dunamale (Aththanagalu Oya) | 3.66 | 🟡 Alert | 0.000 |  |
| 2026-11-29 04:00:59 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.06 | 🟡 Alert | 0.000 |  |
| 2026-11-29 04:01:06 | Ellagawa (Kalu Ganga) | 6.51 | 🟢 Normal | 0.133 | 🔺 Rising |
| 2026-11-29 04:03:22 | Baddegama (Gin Ganga) | 2.61 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-11-29 04:03:49 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-11-29 04:03:00 | Hanwella (Kelani Ganga) | 2.93 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-28 18:01:41 | Thanthirimale (Malwathu Oya) | 1.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 04:03:15 | Glencourse (Kelani Ganga) | 11.23 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 04:00:51 | Wellawaya (Kirindi Oya) | 1.52 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 03:24:40 | Thalgahagoda (Nilwala Ganga) | 1.24 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-11-29 04:01:09 | Nakkala (Kumbukkan Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:07:22 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 04:02:48 | Giriulla (Maha Oya) | 1.97 | 🟢 Normal | 0.000 |  |
| 2026-11-29 04:02:26 | Padiyathalawa (Maduru Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-11-29 04:08:30 | Nagalagam Street (Kelani Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-11-29 04:30:01 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-11-29 04:01:55 | Thaldena (Mahaweli Ganga) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-11-29 04:05:52 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-11-29 04:04:05 | Nawalapitiya (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-11-29 04:03:04 | Norwood (Kelani Ganga) | 0.96 | 🟢 Normal | -0.011 |  |
| 2026-11-29 04:14:36 | Rathnapura (Kalu Ganga) | 4.49 | 🟢 Normal | -0.017 |  |
| 2026-11-29 03:02:15 | Kuda Oya (Kirindi Oya) | 2.09 | 🟢 Normal | -0.020 |  |
| 2026-11-29 04:02:20 | Badalgama (Maha Oya) | 3.25 | 🟢 Normal | -0.021 |  |
| 2026-11-29 04:00:32 | Manampitiya (Mahaweli Ganga) | 1.63 | 🟢 Normal | -0.022 |  |
| 2026-11-29 03:03:15 | Urawa (Nilwala Ganga) | 1.18 | 🟢 Normal | -0.024 |  |
| 2026-11-29 03:12:53 | Magura (Kalu Ganga) | 3.85 | 🟢 Normal | -0.027 |  |
| 2026-11-28 18:03:25 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | -0.029 |  |
| 2026-11-28 18:03:29 | Weraganthota (Mahaweli Ganga) | -1.52 | 🟢 Normal | -0.030 |  |
| 2026-11-29 04:18:47 | Deraniyagala (Kelani Ganga) | 1.14 | 🟢 Normal | -0.058 |  |
| 2026-11-29 04:01:16 | Moragaswewa (Deduru Oya) | 1.52 | 🟢 Normal | -0.070 |  |
| 2026-11-29 04:21:44 | Putupaula (Kalu Ganga) | 1.30 | 🟢 Normal | -0.075 |  |
| 2026-11-29 04:02:08 | Pitabeddara (Nilwala Ganga) | 2.02 | 🟢 Normal | -0.080 |  |
| 2026-11-29 04:17:30 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | -0.109 |  |
| 2026-11-29 04:07:58 | Thawalama (Gin Ganga) | 2.72 | 🟢 Normal | -0.167 |  |
| 2026-11-29 04:02:46 | Horowpothana (Yan Oya) | 2.26 | 🟢 Normal | -1.241 |  |
| 2026-11-29 04:11:36 | Thanamalwila (Kirindi Oya) | 1.84 | 🟢 Normal | -108.000 |  |
| 2026-11-29 04:03:48 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | -288.000 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)