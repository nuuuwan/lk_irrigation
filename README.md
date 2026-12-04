# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_15:10:41-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,436 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 15:10:41 | Baddegama (Gin Ganga) | 3.00 | 🟢 Normal | -0.027 |  |
| 2026-12-04 15:10:08 | Horowpothana (Yan Oya) | 3.76 | 🟢 Normal | 0.000 |  |
| 2026-12-04 15:09:08 | Ellagawa (Kalu Ganga) | 5.54 | 🟢 Normal | -0.037 |  |
| 2026-12-04 15:08:50 | Kithulgala (Kelani Ganga) | 1.72 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 15:08:21 | Thawalama (Gin Ganga) | 2.26 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-04 15:07:05 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | -0.020 |  |
| 2026-12-04 15:06:52 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.029 |  |
| 2026-12-04 15:05:42 | Urawa (Nilwala Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-04 15:05:40 | Magura (Kalu Ganga) | 4.84 | 🟡 Alert | -0.052 |  |
| 2026-12-04 15:05:26 | Badalgama (Maha Oya) | 3.05 | 🟢 Normal | -0.030 |  |
| 2026-12-04 15:05:17 | Katharagama (Menik Ganga) | -0.07 | 🟢 Normal | 0.000 |  |
| 2026-12-04 15:05:17 | Rathnapura (Kalu Ganga) | 1.72 | 🟢 Normal | -0.031 |  |
| 2026-12-04 15:05:03 | Glencourse (Kelani Ganga) | 10.26 | 🟢 Normal | -0.048 |  |
| 2026-12-04 15:05:01 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 15:04:48 | Peradeniya (Mahaweli Ganga) | 2.36 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-04 15:04:32 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-04 15:04:01 | Panadugama (Nilwala Ganga) | 4.95 | 🟢 Normal | -0.015 |  |
| 2026-12-04 15:04:00 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.15 | 🟡 Alert | -0.020 |  |
| 2026-12-04 15:03:48 | Dunamale (Aththanagalu Oya) | 2.62 | 🟢 Normal | -0.058 |  |
| 2026-12-04 15:03:46 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-12-04 15:03:37 | Putupaula (Kalu Ganga) | 1.30 | 🟢 Normal | -0.049 |  |
| 2026-12-04 15:03:33 | Siyambalanduwa (Heda Oya) | 0.96 | 🟢 Normal | -0.010 |  |
| 2026-12-04 15:03:32 | Manampitiya (Mahaweli Ganga) | 1.99 | 🟢 Normal | -0.064 |  |
| 2026-12-04 15:03:27 | Hanwella (Kelani Ganga) | 2.37 | 🟢 Normal | -0.040 |  |
| 2026-12-04 15:02:47 | Moragaswewa (Deduru Oya) | 2.11 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-04 15:02:32 | Nakkala (Kumbukkan Oya) | 1.30 | 🟢 Normal | -0.020 |  |
| 2026-12-04 15:02:27 | Galgamuwa (Mee Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-04 15:02:02 | Giriulla (Maha Oya) | 1.73 | 🟢 Normal | -0.033 |  |
| 2026-12-04 15:02:00 | Pitabeddara (Nilwala Ganga) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-04 15:01:59 | Thaldena (Mahaweli Ganga) | 0.65 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-04 15:01:52 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-04 15:01:41 | Padiyathalawa (Maduru Oya) | 1.25 | 🟢 Normal | -0.110 |  |
| 2026-12-04 15:01:40 | Kuda Oya (Kirindi Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-04 15:01:27 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | -0.030 |  |
| 2026-12-04 15:01:21 | Yaka Wewa (Ma Oya) | 0.90 | 🟢 Normal | -0.030 |  |
| 2026-12-04 15:01:09 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-04 15:00:45 | Thanthirimale (Malwathu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-04 15:00:27 | Weraganthota (Mahaweli Ganga) | -2.15 | 🟢 Normal | 0.000 |  |
| 2026-12-04 15:00:14 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 15:00:14 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.000 |  |
| 2026-12-04 15:04:00 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.15 | 🟡 Alert | -0.020 |  |
| 2026-12-04 15:05:40 | Magura (Kalu Ganga) | 4.84 | 🟡 Alert | -0.052 |  |
| 2026-12-04 15:02:47 | Moragaswewa (Deduru Oya) | 2.11 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-04 15:01:59 | Thaldena (Mahaweli Ganga) | 0.65 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-04 15:04:48 | Peradeniya (Mahaweli Ganga) | 2.36 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-04 15:04:32 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-04 15:08:21 | Thawalama (Gin Ganga) | 2.26 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-04 15:08:50 | Kithulgala (Kelani Ganga) | 1.72 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 15:05:01 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 15:00:27 | Weraganthota (Mahaweli Ganga) | -2.15 | 🟢 Normal | 0.000 |  |
| 2026-12-04 15:01:09 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-04 15:10:08 | Horowpothana (Yan Oya) | 3.76 | 🟢 Normal | 0.000 |  |
| 2026-12-04 15:02:27 | Galgamuwa (Mee Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-04 15:02:00 | Pitabeddara (Nilwala Ganga) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-04 15:01:52 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-04 15:05:17 | Katharagama (Menik Ganga) | -0.07 | 🟢 Normal | 0.000 |  |
| 2026-12-04 15:00:45 | Thanthirimale (Malwathu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-04 15:05:42 | Urawa (Nilwala Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-04 15:01:40 | Kuda Oya (Kirindi Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-04 15:03:46 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-12-04 15:03:33 | Siyambalanduwa (Heda Oya) | 0.96 | 🟢 Normal | -0.010 |  |
| 2026-12-04 15:04:01 | Panadugama (Nilwala Ganga) | 4.95 | 🟢 Normal | -0.015 |  |
| 2026-12-04 15:07:05 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | -0.020 |  |
| 2026-12-04 15:02:32 | Nakkala (Kumbukkan Oya) | 1.30 | 🟢 Normal | -0.020 |  |
| 2026-12-04 15:10:41 | Baddegama (Gin Ganga) | 3.00 | 🟢 Normal | -0.027 |  |
| 2026-12-04 15:06:52 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.029 |  |
| 2026-12-04 15:01:27 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | -0.030 |  |
| 2026-12-04 15:01:21 | Yaka Wewa (Ma Oya) | 0.90 | 🟢 Normal | -0.030 |  |
| 2026-12-04 15:05:26 | Badalgama (Maha Oya) | 3.05 | 🟢 Normal | -0.030 |  |
| 2026-12-04 15:05:17 | Rathnapura (Kalu Ganga) | 1.72 | 🟢 Normal | -0.031 |  |
| 2026-12-04 15:02:02 | Giriulla (Maha Oya) | 1.73 | 🟢 Normal | -0.033 |  |
| 2026-12-04 15:09:08 | Ellagawa (Kalu Ganga) | 5.54 | 🟢 Normal | -0.037 |  |
| 2026-12-04 15:03:27 | Hanwella (Kelani Ganga) | 2.37 | 🟢 Normal | -0.040 |  |
| 2026-12-04 15:05:03 | Glencourse (Kelani Ganga) | 10.26 | 🟢 Normal | -0.048 |  |
| 2026-12-04 15:03:37 | Putupaula (Kalu Ganga) | 1.30 | 🟢 Normal | -0.049 |  |
| 2026-12-04 15:03:48 | Dunamale (Aththanagalu Oya) | 2.62 | 🟢 Normal | -0.058 |  |
| 2026-12-04 15:03:32 | Manampitiya (Mahaweli Ganga) | 1.99 | 🟢 Normal | -0.064 |  |
| 2026-12-04 15:01:41 | Padiyathalawa (Maduru Oya) | 1.25 | 🟢 Normal | -0.110 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)