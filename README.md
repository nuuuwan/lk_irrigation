# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_13:21:29-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,358 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **24** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 13:21:29 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.000 |  |
| 2026-12-04 13:15:44 | Horowpothana (Yan Oya) | 3.76 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:11:34 | Urawa (Nilwala Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-04 13:10:09 | Magura (Kalu Ganga) | 4.94 | 🟡 Alert | -0.029 |  |
| 2026-12-04 13:08:25 | Manampitiya (Mahaweli Ganga) | 2.10 | 🟢 Normal | -0.047 |  |
| 2026-12-04 13:08:23 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:08:09 | Thawalama (Gin Ganga) | 2.21 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-04 13:07:05 | Rathnapura (Kalu Ganga) | 1.79 | 🟢 Normal | -0.038 |  |
| 2026-12-04 13:07:02 | Glencourse (Kelani Ganga) | 10.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 13:06:14 | Panadugama (Nilwala Ganga) | 4.98 | 🟢 Normal | -0.012 |  |
| 2026-12-04 13:06:06 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:06:01 | Thaldena (Mahaweli Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:05:46 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | -0.019 |  |
| 2026-12-04 13:05:01 | Padiyathalawa (Maduru Oya) | 1.30 | 🟢 Normal | 0.325 | 🔺 Rising |
| 2026-12-04 13:04:56 | Siyambalanduwa (Heda Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:04:50 | Katharagama (Menik Ganga) | -0.06 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:04:33 | Baddegama (Gin Ganga) | 3.06 | 🟢 Normal | -0.011 |  |
| 2026-12-04 13:04:21 | Badalgama (Maha Oya) | 3.10 | 🟢 Normal | -0.021 |  |
| 2026-12-04 13:03:51 | Galgamuwa (Mee Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:03:45 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:03:37 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.077 |  |
| 2026-12-04 13:03:30 | Putupaula (Kalu Ganga) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-04 13:03:12 | Weraganthota (Mahaweli Ganga) | -2.11 | 🟢 Normal | -0.127 |  |
| 2026-12-04 13:03:10 | Hanwella (Kelani Ganga) | 2.46 | 🟢 Normal | -0.049 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 13:21:29 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.000 |  |
| 2026-12-04 13:02:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.20 | 🟡 Alert | -0.020 |  |
| 2026-12-04 13:10:09 | Magura (Kalu Ganga) | 4.94 | 🟡 Alert | -0.029 |  |
| 2026-12-04 13:05:01 | Padiyathalawa (Maduru Oya) | 1.30 | 🟢 Normal | 0.325 | 🔺 Rising |
| 2026-12-04 13:00:36 | Moragaswewa (Deduru Oya) | 1.91 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-04 13:08:09 | Thawalama (Gin Ganga) | 2.21 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-04 13:02:33 | Peradeniya (Mahaweli Ganga) | 2.30 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-04 13:02:17 | Thanamalwila (Kirindi Oya) | 1.43 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-04 13:07:02 | Glencourse (Kelani Ganga) | 10.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 13:02:15 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:15:44 | Horowpothana (Yan Oya) | 3.76 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:03:51 | Galgamuwa (Mee Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:01:10 | Pitabeddara (Nilwala Ganga) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:06:06 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:03:45 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:04:56 | Siyambalanduwa (Heda Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:06:01 | Thaldena (Mahaweli Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:04:50 | Katharagama (Menik Ganga) | -0.06 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:08:23 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:00:58 | Thanthirimale (Malwathu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:01:13 | Kuda Oya (Kirindi Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:11:34 | Urawa (Nilwala Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-04 13:03:30 | Putupaula (Kalu Ganga) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-04 13:02:13 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-04 13:04:33 | Baddegama (Gin Ganga) | 3.06 | 🟢 Normal | -0.011 |  |
| 2026-12-04 13:06:14 | Panadugama (Nilwala Ganga) | 4.98 | 🟢 Normal | -0.012 |  |
| 2026-12-04 13:05:46 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | -0.019 |  |
| 2026-12-04 13:04:21 | Badalgama (Maha Oya) | 3.10 | 🟢 Normal | -0.021 |  |
| 2026-12-04 13:01:12 | Giriulla (Maha Oya) | 1.79 | 🟢 Normal | -0.030 |  |
| 2026-12-04 13:07:05 | Rathnapura (Kalu Ganga) | 1.79 | 🟢 Normal | -0.038 |  |
| 2026-12-04 13:00:35 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.040 |  |
| 2026-12-04 13:02:44 | Nakkala (Kumbukkan Oya) | 1.34 | 🟢 Normal | -0.040 |  |
| 2026-12-04 13:01:32 | Ellagawa (Kalu Ganga) | 5.62 | 🟢 Normal | -0.040 |  |
| 2026-12-04 13:08:25 | Manampitiya (Mahaweli Ganga) | 2.10 | 🟢 Normal | -0.047 |  |
| 2026-12-04 13:02:08 | Yaka Wewa (Ma Oya) | 0.97 | 🟢 Normal | -0.049 |  |
| 2026-12-04 13:03:10 | Hanwella (Kelani Ganga) | 2.46 | 🟢 Normal | -0.049 |  |
| 2026-12-04 13:02:37 | Dunamale (Aththanagalu Oya) | 2.74 | 🟢 Normal | -0.060 |  |
| 2026-12-04 13:03:37 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.077 |  |
| 2026-12-04 13:03:12 | Weraganthota (Mahaweli Ganga) | -2.11 | 🟢 Normal | -0.127 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)