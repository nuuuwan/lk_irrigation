# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--24_21:09:17-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **351,597 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 21:09:17 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:08:52 | Hanwella (Kelani Ganga) | 0.82 | 🟢 Normal | -0.019 |  |
| 2026-12-24 21:05:59 | Manampitiya (Mahaweli Ganga) | 2.85 | 🟢 Normal | 0.164 | 🔺 Rising |
| 2026-12-24 21:05:58 | Baddegama (Gin Ganga) | 1.87 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-24 21:05:42 | Ellagawa (Kalu Ganga) | 4.62 | 🟢 Normal | -0.022 |  |
| 2026-12-24 21:05:41 | Glencourse (Kelani Ganga) | 9.07 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-24 21:05:18 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:05:07 | Urawa (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.097 | 🔺 Rising |
| 2026-12-24 21:04:09 | Thalgahagoda (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:04:06 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | -0.087 |  |
| 2026-12-24 21:04:01 | Giriulla (Maha Oya) | 1.23 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-24 21:03:59 | Thawalama (Gin Ganga) | 1.74 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-24 21:03:51 | Rathnapura (Kalu Ganga) | 1.14 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-24 21:03:50 | Moragaswewa (Deduru Oya) | 0.50 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 21:03:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.46 | 🟢 Normal | -0.020 |  |
| 2026-12-24 21:03:29 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:03:28 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 21:03:11 | Panadugama (Nilwala Ganga) | 3.59 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-24 21:03:04 | Nagalagam Street (Kelani Ganga) | 0.18 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:03:01 | Nakkala (Kumbukkan Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:02:40 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:02:40 | Thaldena (Mahaweli Ganga) | 0.73 | 🟢 Normal | -0.011 |  |
| 2026-12-24 21:02:29 | Badalgama (Maha Oya) | 2.36 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 21:02:17 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | -0.113 |  |
| 2026-12-24 21:02:16 | Magura (Kalu Ganga) | 1.96 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-24 21:02:09 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-24 21:02:07 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:01:56 | Peradeniya (Mahaweli Ganga) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:01:50 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.081 |  |
| 2026-12-24 21:01:47 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:01:40 | Siyambalanduwa (Heda Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:01:29 | Putupaula (Kalu Ganga) | 0.28 | 🟢 Normal | -0.102 |  |
| 2026-12-24 21:01:19 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 21:01:09 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | -0.005 |  |
| 2026-12-24 21:01:04 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 21:05:59 | Manampitiya (Mahaweli Ganga) | 2.85 | 🟢 Normal | 0.164 | 🔺 Rising |
| 2026-12-24 21:05:07 | Urawa (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.097 | 🔺 Rising |
| 2026-12-24 21:02:16 | Magura (Kalu Ganga) | 1.96 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-24 21:03:11 | Panadugama (Nilwala Ganga) | 3.59 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-24 21:05:41 | Glencourse (Kelani Ganga) | 9.07 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-24 21:02:09 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-24 21:05:58 | Baddegama (Gin Ganga) | 1.87 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-24 21:03:59 | Thawalama (Gin Ganga) | 1.74 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-24 21:03:51 | Rathnapura (Kalu Ganga) | 1.14 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-24 21:04:01 | Giriulla (Maha Oya) | 1.23 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-24 18:02:09 | Thanthirimale (Malwathu Oya) | 1.15 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 21:03:50 | Moragaswewa (Deduru Oya) | 0.50 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 18:00:14 | Weraganthota (Mahaweli Ganga) | -1.27 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-24 21:02:29 | Badalgama (Maha Oya) | 2.36 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 21:03:28 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 21:01:19 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 18:10:34 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-24 21:03:01 | Nakkala (Kumbukkan Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:02:07 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:05:18 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:01:47 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:02:40 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:09:17 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:03:04 | Nagalagam Street (Kelani Ganga) | 0.18 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:01:04 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:01:40 | Siyambalanduwa (Heda Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:04:18 | Dunamale (Aththanagalu Oya) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:03:29 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:01:56 | Peradeniya (Mahaweli Ganga) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:04:09 | Thalgahagoda (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:01:09 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | -0.005 |  |
| 2026-12-24 21:02:40 | Thaldena (Mahaweli Ganga) | 0.73 | 🟢 Normal | -0.011 |  |
| 2026-12-24 21:08:52 | Hanwella (Kelani Ganga) | 0.82 | 🟢 Normal | -0.019 |  |
| 2026-12-24 21:03:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.46 | 🟢 Normal | -0.020 |  |
| 2026-12-24 21:05:42 | Ellagawa (Kalu Ganga) | 4.62 | 🟢 Normal | -0.022 |  |
| 2026-12-24 21:01:50 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.081 |  |
| 2026-12-24 21:04:06 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | -0.087 |  |
| 2026-12-24 21:01:29 | Putupaula (Kalu Ganga) | 0.28 | 🟢 Normal | -0.102 |  |
| 2026-12-24 21:02:17 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | -0.113 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)