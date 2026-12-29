# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--29_23:31:52-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,135 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 23:31:52 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.043 |  |
| 2026-12-29 23:20:19 | Nawalapitiya (Mahaweli Ganga) | 1.48 | 🟢 Normal | 0.149 | 🔺 Rising |
| 2026-12-29 23:16:50 | Thalgahagoda (Nilwala Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-29 23:13:38 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.31 | 🟢 Normal | -0.027 |  |
| 2026-12-29 23:12:49 | Moraketiya (Walawe Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-29 23:12:02 | Panadugama (Nilwala Ganga) | 3.61 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-29 23:10:56 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-29 23:09:23 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-29 23:08:02 | Baddegama (Gin Ganga) | 1.55 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-29 23:07:42 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-29 23:06:41 | Katharagama (Menik Ganga) | 0.22 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-29 23:06:19 | Putupaula (Kalu Ganga) | 0.57 | 🟢 Normal | -0.086 |  |
| 2026-12-29 23:06:01 | Holombuwa (Kelani Ganga) | 0.51 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-29 23:05:45 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-29 23:05:45 | Padiyathalawa (Maduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-29 23:04:35 | Siyambalanduwa (Heda Oya) | 3.90 | 🟢 Normal | 0.966 | 🔺 Rising |
| 2026-12-29 23:04:16 | Thawalama (Gin Ganga) | 1.68 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-29 23:04:11 | Urawa (Nilwala Ganga) | 0.62 | 🟢 Normal | -0.010 |  |
| 2026-12-29 23:03:34 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-29 23:02:28 | Deraniyagala (Kelani Ganga) | 0.88 | 🟢 Normal | -0.030 |  |
| 2026-12-29 23:02:21 | Hanwella (Kelani Ganga) | 1.05 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-29 23:02:19 | Thaldena (Mahaweli Ganga) | 1.87 | 🟢 Normal | -0.050 |  |
| 2026-12-29 23:02:19 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-29 23:02:08 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-29 23:02:03 | Glencourse (Kelani Ganga) | 10.33 | 🟢 Normal | 0.473 | 🔺 Rising |
| 2026-12-29 23:01:40 | Moragaswewa (Deduru Oya) | 0.52 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-29 23:01:11 | Ellagawa (Kalu Ganga) | 5.06 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-29 23:01:01 | Horowpothana (Yan Oya) | 2.54 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-29 23:01:01 | Pitabeddara (Nilwala Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-29 23:01:01 | Manampitiya (Mahaweli Ganga) | 2.00 | 🟢 Normal | -0.021 |  |
| 2026-12-29 23:00:42 | Nakkala (Kumbukkan Oya) | 3.80 | 🟢 Normal | 0.841 | 🔺 Rising |
| 2026-12-29 23:00:34 | Wellawaya (Kirindi Oya) | 2.22 | 🟢 Normal | 0.259 | 🔺 Rising |
| 2026-12-29 23:00:08 | Peradeniya (Mahaweli Ganga) | 2.46 | 🟢 Normal | -0.011 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 23:04:35 | Siyambalanduwa (Heda Oya) | 3.90 | 🟢 Normal | 0.966 | 🔺 Rising |
| 2026-12-29 23:00:42 | Nakkala (Kumbukkan Oya) | 3.80 | 🟢 Normal | 0.841 | 🔺 Rising |
| 2026-12-29 23:02:03 | Glencourse (Kelani Ganga) | 10.33 | 🟢 Normal | 0.473 | 🔺 Rising |
| 2026-12-29 23:00:34 | Wellawaya (Kirindi Oya) | 2.22 | 🟢 Normal | 0.259 | 🔺 Rising |
| 2026-12-29 23:20:19 | Nawalapitiya (Mahaweli Ganga) | 1.48 | 🟢 Normal | 0.149 | 🔺 Rising |
| 2026-12-29 22:10:00 | Dunamale (Aththanagalu Oya) | 1.35 | 🟢 Normal | 0.141 | 🔺 Rising |
| 2026-12-29 23:01:40 | Moragaswewa (Deduru Oya) | 0.52 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-29 23:02:21 | Hanwella (Kelani Ganga) | 1.05 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-29 23:08:02 | Baddegama (Gin Ganga) | 1.55 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-29 23:04:16 | Thawalama (Gin Ganga) | 1.68 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-29 23:06:01 | Holombuwa (Kelani Ganga) | 0.51 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-29 23:01:01 | Horowpothana (Yan Oya) | 2.54 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-29 23:01:11 | Ellagawa (Kalu Ganga) | 5.06 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-29 23:06:41 | Katharagama (Menik Ganga) | 0.22 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-29 23:12:02 | Panadugama (Nilwala Ganga) | 3.61 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-29 18:01:37 | Galgamuwa (Mee Oya) | 0.84 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-29 23:10:56 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-29 23:09:23 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-29 23:02:08 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-29 23:03:34 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-29 23:01:01 | Pitabeddara (Nilwala Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-29 23:05:45 | Padiyathalawa (Maduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-29 23:12:49 | Moraketiya (Walawe Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-29 23:05:45 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-29 18:07:48 | Thanthirimale (Malwathu Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-29 23:16:50 | Thalgahagoda (Nilwala Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-29 23:02:19 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-29 23:07:42 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-29 23:04:11 | Urawa (Nilwala Ganga) | 0.62 | 🟢 Normal | -0.010 |  |
| 2026-12-29 23:00:08 | Peradeniya (Mahaweli Ganga) | 2.46 | 🟢 Normal | -0.011 |  |
| 2026-12-29 22:09:25 | Rathnapura (Kalu Ganga) | 1.40 | 🟢 Normal | -0.019 |  |
| 2026-12-29 23:01:01 | Manampitiya (Mahaweli Ganga) | 2.00 | 🟢 Normal | -0.021 |  |
| 2026-12-29 23:13:38 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.31 | 🟢 Normal | -0.027 |  |
| 2026-12-29 22:01:50 | Magura (Kalu Ganga) | 2.17 | 🟢 Normal | -0.030 |  |
| 2026-12-29 23:02:28 | Deraniyagala (Kelani Ganga) | 0.88 | 🟢 Normal | -0.030 |  |
| 2026-12-29 18:00:13 | Weraganthota (Mahaweli Ganga) | -1.30 | 🟢 Normal | -0.040 |  |
| 2026-12-29 23:31:52 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.043 |  |
| 2026-12-29 23:02:19 | Thaldena (Mahaweli Ganga) | 1.87 | 🟢 Normal | -0.050 |  |
| 2026-12-29 23:06:19 | Putupaula (Kalu Ganga) | 0.57 | 🟢 Normal | -0.086 |  |

## River Water Level Charts by Station

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)