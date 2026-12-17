# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--17_17:32:35-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **345,164 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 17:32:35 | Panadugama (Nilwala Ganga) | 3.33 | 🟢 Normal | -0.014 |  |
| 2026-12-17 17:21:59 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-17 17:13:53 | Urawa (Nilwala Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:13:10 | Peradeniya (Mahaweli Ganga) | 2.69 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-17 17:12:56 | Dunamale (Aththanagalu Oya) | 1.84 | 🟢 Normal | -0.041 |  |
| 2026-12-17 17:08:53 | Kithulgala (Kelani Ganga) | 1.94 | 🟢 Normal | 0.127 | 🔺 Rising |
| 2026-12-17 17:08:31 | Baddegama (Gin Ganga) | 1.31 | 🟢 Normal | -0.028 |  |
| 2026-12-17 17:06:50 | Padiyathalawa (Maduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:06:14 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:05:37 | Norwood (Kelani Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:05:33 | Holombuwa (Kelani Ganga) | 0.66 | 🟢 Normal | -0.010 |  |
| 2026-12-17 17:05:00 | Ellagawa (Kalu Ganga) | 5.16 | 🟢 Normal | -0.019 |  |
| 2026-12-17 17:04:44 | Badalgama (Maha Oya) | 2.79 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:04:35 | Thawalama (Gin Ganga) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:04:31 | Siyambalanduwa (Heda Oya) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:04:13 | Thanthirimale (Malwathu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:04:02 | Katharagama (Menik Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:04:02 | Rathnapura (Kalu Ganga) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:03:49 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-17 17:03:33 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-17 17:03:18 | Putupaula (Kalu Ganga) | 0.63 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-17 17:03:06 | Glencourse (Kelani Ganga) | 9.94 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:03:02 | Wellawaya (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:03:02 | Hanwella (Kelani Ganga) | 1.80 | 🟢 Normal | -0.030 |  |
| 2026-12-17 17:02:46 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:02:45 | Galgamuwa (Mee Oya) | 0.97 | 🟢 Normal | -0.021 |  |
| 2026-12-17 17:02:23 | Deraniyagala (Kelani Ganga) | 0.66 | 🟢 Normal | -0.050 |  |
| 2026-12-17 17:02:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.34 | 🟢 Normal | -0.070 |  |
| 2026-12-17 17:02:16 | Moraketiya (Walawe Ganga) | 1.65 | 🟢 Normal | -0.030 |  |
| 2026-12-17 17:02:16 | Manampitiya (Mahaweli Ganga) | 2.53 | 🟢 Normal | -0.048 |  |
| 2026-12-17 17:02:14 | Giriulla (Maha Oya) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-17 17:01:56 | Magura (Kalu Ganga) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:01:45 | Moragaswewa (Deduru Oya) | 1.35 | 🟢 Normal | -0.020 |  |
| 2026-12-17 17:01:25 | Thaldena (Mahaweli Ganga) | 0.76 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-17 17:01:19 | Pitabeddara (Nilwala Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:01:17 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:00:56 | Weraganthota (Mahaweli Ganga) | -1.29 | 🟢 Normal | -0.086 |  |
| 2026-12-17 17:00:13 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | -0.012 |  |
| 2026-12-17 17:00:08 | Thalgahagoda (Nilwala Ganga) | 0.54 | 🟢 Normal | -0.047 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 17:08:53 | Kithulgala (Kelani Ganga) | 1.94 | 🟢 Normal | 0.127 | 🔺 Rising |
| 2026-12-17 17:03:18 | Putupaula (Kalu Ganga) | 0.63 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-17 17:03:49 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-17 17:13:10 | Peradeniya (Mahaweli Ganga) | 2.69 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-17 17:01:25 | Thaldena (Mahaweli Ganga) | 0.76 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-17 17:21:59 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-17 17:03:02 | Wellawaya (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:02:46 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:01:56 | Magura (Kalu Ganga) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:01:19 | Pitabeddara (Nilwala Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:05:37 | Norwood (Kelani Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:06:50 | Padiyathalawa (Maduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:03:06 | Glencourse (Kelani Ganga) | 9.94 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:04:31 | Siyambalanduwa (Heda Oya) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:04:02 | Katharagama (Menik Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:04:44 | Badalgama (Maha Oya) | 2.79 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:04:02 | Rathnapura (Kalu Ganga) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:04:13 | Thanthirimale (Malwathu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:04:35 | Thawalama (Gin Ganga) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:13:53 | Urawa (Nilwala Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:06:14 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:01:17 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-17 17:03:33 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-17 17:02:14 | Giriulla (Maha Oya) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-17 17:05:33 | Holombuwa (Kelani Ganga) | 0.66 | 🟢 Normal | -0.010 |  |
| 2026-12-17 17:00:13 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | -0.012 |  |
| 2026-12-17 17:32:35 | Panadugama (Nilwala Ganga) | 3.33 | 🟢 Normal | -0.014 |  |
| 2026-12-17 17:05:00 | Ellagawa (Kalu Ganga) | 5.16 | 🟢 Normal | -0.019 |  |
| 2026-12-17 17:01:45 | Moragaswewa (Deduru Oya) | 1.35 | 🟢 Normal | -0.020 |  |
| 2026-12-17 17:02:45 | Galgamuwa (Mee Oya) | 0.97 | 🟢 Normal | -0.021 |  |
| 2026-12-17 17:08:31 | Baddegama (Gin Ganga) | 1.31 | 🟢 Normal | -0.028 |  |
| 2026-12-17 17:03:02 | Hanwella (Kelani Ganga) | 1.80 | 🟢 Normal | -0.030 |  |
| 2026-12-17 17:02:16 | Moraketiya (Walawe Ganga) | 1.65 | 🟢 Normal | -0.030 |  |
| 2026-12-17 17:12:56 | Dunamale (Aththanagalu Oya) | 1.84 | 🟢 Normal | -0.041 |  |
| 2026-12-17 17:00:08 | Thalgahagoda (Nilwala Ganga) | 0.54 | 🟢 Normal | -0.047 |  |
| 2026-12-17 17:02:16 | Manampitiya (Mahaweli Ganga) | 2.53 | 🟢 Normal | -0.048 |  |
| 2026-12-17 17:02:23 | Deraniyagala (Kelani Ganga) | 0.66 | 🟢 Normal | -0.050 |  |
| 2026-12-17 17:02:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.34 | 🟢 Normal | -0.070 |  |
| 2026-12-17 17:00:56 | Weraganthota (Mahaweli Ganga) | -1.29 | 🟢 Normal | -0.086 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)