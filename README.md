# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_15:20:51-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **328,969 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 15:20:51 | Moragaswewa (Deduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-11-29 15:17:45 | Thalgahagoda (Nilwala Ganga) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-11-29 15:10:52 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 15:09:41 | Magura (Kalu Ganga) | 2.50 | 🟢 Normal | -0.090 |  |
| 2026-11-29 15:09:24 | Panadugama (Nilwala Ganga) | 5.05 | 🟡 Alert | -0.049 |  |
| 2026-11-29 15:09:05 | Urawa (Nilwala Ganga) | 1.37 | 🟢 Normal | 0.459 | 🔺 Rising |
| 2026-11-29 15:08:10 | Padiyathalawa (Maduru Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-11-29 15:07:50 | Baddegama (Gin Ganga) | 2.60 | 🟢 Normal | -0.020 |  |
| 2026-11-29 15:07:46 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-11-29 15:06:36 | Peradeniya (Mahaweli Ganga) | 2.48 | 🟢 Normal | -0.020 |  |
| 2026-11-29 15:06:08 | Galgamuwa (Mee Oya) | 0.26 | 🟢 Normal | -0.019 |  |
| 2026-11-29 15:05:56 | Pitabeddara (Nilwala Ganga) | 1.42 | 🟢 Normal | -0.021 |  |
| 2026-11-29 15:05:51 | Rathnapura (Kalu Ganga) | 2.80 | 🟢 Normal | -0.120 |  |
| 2026-11-29 15:05:30 | Katharagama (Menik Ganga) | 0.36 | 🟢 Normal | -0.010 |  |
| 2026-11-29 15:05:01 | Glencourse (Kelani Ganga) | 10.36 | 🟢 Normal | -0.120 |  |
| 2026-11-29 15:04:57 | Putupaula (Kalu Ganga) | 1.46 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-29 15:03:26 | Giriulla (Maha Oya) | 1.80 | 🟢 Normal | -0.020 |  |
| 2026-11-29 15:03:19 | Thawalama (Gin Ganga) | 1.93 | 🟢 Normal | -0.030 |  |
| 2026-11-29 15:03:12 | Hanwella (Kelani Ganga) | 2.58 | 🟢 Normal | -0.060 |  |
| 2026-11-29 15:03:04 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-11-29 15:02:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.75 | 🟢 Normal | -0.050 |  |
| 2026-11-29 15:02:28 | Manampitiya (Mahaweli Ganga) | 1.75 | 🟢 Normal | -0.089 |  |
| 2026-11-29 15:02:19 | Holombuwa (Kelani Ganga) | 0.96 | 🟢 Normal | -0.023 |  |
| 2026-11-29 15:02:18 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-11-29 15:02:17 | Badalgama (Maha Oya) | 3.09 | 🟢 Normal | -0.010 |  |
| 2026-11-29 15:02:17 | Thanamalwila (Kirindi Oya) | 1.65 | 🟢 Normal | -0.010 |  |
| 2026-11-29 15:02:17 | Deraniyagala (Kelani Ganga) | 0.86 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-11-29 15:02:17 | Dunamale (Aththanagalu Oya) | 2.96 | 🟢 Normal | -0.121 |  |
| 2026-11-29 15:02:13 | Thanthirimale (Malwathu Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-11-29 15:02:09 | Kuda Oya (Kirindi Oya) | 1.94 | 🟢 Normal | -0.010 |  |
| 2026-11-29 15:02:09 | Siyambalanduwa (Heda Oya) | 0.68 | 🟢 Normal | -0.010 |  |
| 2026-11-29 15:02:04 | Thaldena (Mahaweli Ganga) | 0.58 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-11-29 15:02:00 | Moragaswewa (Deduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-11-29 15:01:49 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-11-29 15:01:49 | Ellagawa (Kalu Ganga) | 6.89 | 🟢 Normal | -0.040 |  |
| 2026-11-29 15:01:31 | Nakkala (Kumbukkan Oya) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-11-29 15:01:14 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | 0.000 |  |
| 2026-11-29 15:00:47 | Moraketiya (Walawe Ganga) | 1.78 | 🟢 Normal | -0.045 |  |
| 2026-11-29 15:00:42 | Weraganthota (Mahaweli Ganga) | -2.50 | 🟢 Normal | -0.180 |  |
| 2026-11-29 15:00:14 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 15:09:24 | Panadugama (Nilwala Ganga) | 5.05 | 🟡 Alert | -0.049 |  |
| 2026-11-29 15:09:05 | Urawa (Nilwala Ganga) | 1.37 | 🟢 Normal | 0.459 | 🔺 Rising |
| 2026-11-29 15:02:17 | Deraniyagala (Kelani Ganga) | 0.86 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-11-29 15:07:46 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-11-29 15:02:04 | Thaldena (Mahaweli Ganga) | 0.58 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-11-29 15:04:57 | Putupaula (Kalu Ganga) | 1.46 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-29 15:03:04 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-11-29 15:01:31 | Nakkala (Kumbukkan Oya) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-11-29 15:20:51 | Moragaswewa (Deduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-11-29 15:01:49 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-11-29 15:10:52 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 15:01:14 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | 0.000 |  |
| 2026-11-29 15:02:18 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-11-29 15:08:10 | Padiyathalawa (Maduru Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-11-29 15:02:13 | Thanthirimale (Malwathu Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-11-29 15:17:45 | Thalgahagoda (Nilwala Ganga) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-11-29 15:02:17 | Thanamalwila (Kirindi Oya) | 1.65 | 🟢 Normal | -0.010 |  |
| 2026-11-29 15:02:09 | Siyambalanduwa (Heda Oya) | 0.68 | 🟢 Normal | -0.010 |  |
| 2026-11-29 15:02:17 | Badalgama (Maha Oya) | 3.09 | 🟢 Normal | -0.010 |  |
| 2026-11-29 15:05:30 | Katharagama (Menik Ganga) | 0.36 | 🟢 Normal | -0.010 |  |
| 2026-11-29 15:02:09 | Kuda Oya (Kirindi Oya) | 1.94 | 🟢 Normal | -0.010 |  |
| 2026-11-29 15:06:08 | Galgamuwa (Mee Oya) | 0.26 | 🟢 Normal | -0.019 |  |
| 2026-11-29 15:06:36 | Peradeniya (Mahaweli Ganga) | 2.48 | 🟢 Normal | -0.020 |  |
| 2026-11-29 15:03:26 | Giriulla (Maha Oya) | 1.80 | 🟢 Normal | -0.020 |  |
| 2026-11-29 15:00:14 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | -0.020 |  |
| 2026-11-29 15:07:50 | Baddegama (Gin Ganga) | 2.60 | 🟢 Normal | -0.020 |  |
| 2026-11-29 15:05:56 | Pitabeddara (Nilwala Ganga) | 1.42 | 🟢 Normal | -0.021 |  |
| 2026-11-29 15:02:19 | Holombuwa (Kelani Ganga) | 0.96 | 🟢 Normal | -0.023 |  |
| 2026-11-29 15:03:19 | Thawalama (Gin Ganga) | 1.93 | 🟢 Normal | -0.030 |  |
| 2026-11-29 15:01:49 | Ellagawa (Kalu Ganga) | 6.89 | 🟢 Normal | -0.040 |  |
| 2026-11-29 15:00:47 | Moraketiya (Walawe Ganga) | 1.78 | 🟢 Normal | -0.045 |  |
| 2026-11-29 15:02:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.75 | 🟢 Normal | -0.050 |  |
| 2026-11-29 15:03:12 | Hanwella (Kelani Ganga) | 2.58 | 🟢 Normal | -0.060 |  |
| 2026-11-29 15:02:28 | Manampitiya (Mahaweli Ganga) | 1.75 | 🟢 Normal | -0.089 |  |
| 2026-11-29 15:09:41 | Magura (Kalu Ganga) | 2.50 | 🟢 Normal | -0.090 |  |
| 2026-11-29 15:05:01 | Glencourse (Kelani Ganga) | 10.36 | 🟢 Normal | -0.120 |  |
| 2026-11-29 15:05:51 | Rathnapura (Kalu Ganga) | 2.80 | 🟢 Normal | -0.120 |  |
| 2026-11-29 15:02:17 | Dunamale (Aththanagalu Oya) | 2.96 | 🟢 Normal | -0.121 |  |
| 2026-11-29 15:00:42 | Weraganthota (Mahaweli Ganga) | -2.50 | 🟢 Normal | -0.180 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)