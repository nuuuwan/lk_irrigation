# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--24_13:19:33-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **351,290 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 13:19:33 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | -0.009 |  |
| 2026-12-24 13:17:31 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-24 13:14:24 | Baddegama (Gin Ganga) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-24 13:14:10 | Thalgahagoda (Nilwala Ganga) | 0.80 | 🟢 Normal | -0.021 |  |
| 2026-12-24 13:13:49 | Moragaswewa (Deduru Oya) | 0.49 | 🟢 Normal | -0.008 |  |
| 2026-12-24 13:10:48 | Thawalama (Gin Ganga) | 1.68 | 🟢 Normal | -0.018 |  |
| 2026-12-24 13:07:07 | Panadugama (Nilwala Ganga) | 3.79 | 🟢 Normal | -0.066 |  |
| 2026-12-24 13:06:24 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-24 13:05:18 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-24 13:04:50 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.237 | 🔺 Rising |
| 2026-12-24 13:04:50 | Padiyathalawa (Maduru Oya) | 2.25 | 🟢 Normal | -0.051 |  |
| 2026-12-24 13:04:44 | Peradeniya (Mahaweli Ganga) | 2.25 | 🟢 Normal | -0.048 |  |
| 2026-12-24 13:04:03 | Giriulla (Maha Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-24 13:04:00 | Glencourse (Kelani Ganga) | 9.15 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-24 13:03:57 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | -0.019 |  |
| 2026-12-24 13:03:50 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-24 13:03:32 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | -0.010 |  |
| 2026-12-24 13:03:30 | Thaldena (Mahaweli Ganga) | 0.92 | 🟢 Normal | -0.030 |  |
| 2026-12-24 13:03:23 | Weraganthota (Mahaweli Ganga) | -1.21 | 🟢 Normal | -0.029 |  |
| 2026-12-24 13:03:04 | Putupaula (Kalu Ganga) | 0.58 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-24 13:02:55 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-24 13:02:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.19 | 🟢 Normal | -0.090 |  |
| 2026-12-24 13:02:39 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | -0.021 |  |
| 2026-12-24 13:02:37 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-24 13:02:35 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | 0.222 | 🔺 Rising |
| 2026-12-24 13:02:35 | Siyambalanduwa (Heda Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-24 13:02:33 | Deraniyagala (Kelani Ganga) | 0.48 | 🟢 Normal | -0.040 |  |
| 2026-12-24 13:02:28 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-12-24 13:02:19 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-24 13:02:17 | Rathnapura (Kalu Ganga) | 1.12 | 🟢 Normal | -0.020 |  |
| 2026-12-24 13:02:07 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 13:02:00 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-24 13:01:55 | Pitabeddara (Nilwala Ganga) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-24 13:01:46 | Ellagawa (Kalu Ganga) | 4.75 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 13:01:24 | Manampitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 13:01:11 | Thanthirimale (Malwathu Oya) | 1.10 | 🟢 Normal | -0.020 |  |
| 2026-12-24 13:00:29 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-24 13:00:06 | Nakkala (Kumbukkan Oya) | 1.20 | 🟢 Normal | 0.111 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 13:04:50 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.237 | 🔺 Rising |
| 2026-12-24 13:02:35 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | 0.222 | 🔺 Rising |
| 2026-12-24 13:00:06 | Nakkala (Kumbukkan Oya) | 1.20 | 🟢 Normal | 0.111 | 🔺 Rising |
| 2026-12-24 13:03:04 | Putupaula (Kalu Ganga) | 0.58 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-24 13:00:29 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-24 13:04:00 | Glencourse (Kelani Ganga) | 9.15 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-24 13:02:37 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-24 13:01:24 | Manampitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 13:01:46 | Ellagawa (Kalu Ganga) | 4.75 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 13:02:07 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 13:04:03 | Giriulla (Maha Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-24 13:02:28 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-12-24 13:01:55 | Pitabeddara (Nilwala Ganga) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-24 13:14:24 | Baddegama (Gin Ganga) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-24 13:02:35 | Siyambalanduwa (Heda Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-24 13:02:19 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-24 13:06:24 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-24 13:17:31 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-24 13:05:18 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-24 13:02:00 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-24 13:13:49 | Moragaswewa (Deduru Oya) | 0.49 | 🟢 Normal | -0.008 |  |
| 2026-12-24 13:19:33 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | -0.009 |  |
| 2026-12-24 13:03:50 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-24 13:03:32 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | -0.010 |  |
| 2026-12-24 13:02:55 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-24 13:10:48 | Thawalama (Gin Ganga) | 1.68 | 🟢 Normal | -0.018 |  |
| 2026-12-24 13:03:57 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | -0.019 |  |
| 2026-12-24 13:02:17 | Rathnapura (Kalu Ganga) | 1.12 | 🟢 Normal | -0.020 |  |
| 2026-12-24 13:01:11 | Thanthirimale (Malwathu Oya) | 1.10 | 🟢 Normal | -0.020 |  |
| 2026-12-24 13:14:10 | Thalgahagoda (Nilwala Ganga) | 0.80 | 🟢 Normal | -0.021 |  |
| 2026-12-24 13:02:39 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | -0.021 |  |
| 2026-12-24 13:03:23 | Weraganthota (Mahaweli Ganga) | -1.21 | 🟢 Normal | -0.029 |  |
| 2026-12-24 13:03:30 | Thaldena (Mahaweli Ganga) | 0.92 | 🟢 Normal | -0.030 |  |
| 2026-12-24 13:02:33 | Deraniyagala (Kelani Ganga) | 0.48 | 🟢 Normal | -0.040 |  |
| 2026-12-24 13:04:44 | Peradeniya (Mahaweli Ganga) | 2.25 | 🟢 Normal | -0.048 |  |
| 2026-12-24 13:04:50 | Padiyathalawa (Maduru Oya) | 2.25 | 🟢 Normal | -0.051 |  |
| 2026-12-24 13:07:07 | Panadugama (Nilwala Ganga) | 3.79 | 🟢 Normal | -0.066 |  |
| 2026-12-24 13:02:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.19 | 🟢 Normal | -0.090 |  |
| 2026-12-24 12:06:14 | Magura (Kalu Ganga) | 1.95 | 🟢 Normal | -0.179 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)