# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--20_07:28:56-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **347,467 measurements** from **39** stations.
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
| 2026-12-20 07:28:56 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:21:06 | Padiyathalawa (Maduru Oya) | 1.01 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-20 07:15:59 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:15:18 | Urawa (Nilwala Ganga) | 1.15 | 🟢 Normal | -0.027 |  |
| 2026-12-20 07:14:56 | Baddegama (Gin Ganga) | 1.23 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-20 07:14:13 | Thalgahagoda (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:13:23 | Rathnapura (Kalu Ganga) | 1.24 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-20 07:10:01 | Panadugama (Nilwala Ganga) | 3.82 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:09:40 | Thaldena (Mahaweli Ganga) | 1.10 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-20 07:08:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.09 | 🟢 Normal | -0.138 |  |
| 2026-12-20 07:08:10 | Panadugama (Nilwala Ganga) | 3.82 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:08:10 | Glencourse (Kelani Ganga) | 9.61 | 🟢 Normal | -0.047 |  |
| 2026-12-20 07:07:33 | Kithulgala (Kelani Ganga) | 1.91 | 🟢 Normal | 0.116 | 🔺 Rising |
| 2026-12-20 07:07:16 | Giriulla (Maha Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:07:08 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:07:04 | Dunamale (Aththanagalu Oya) | 1.16 | 🟢 Normal | -0.019 |  |
| 2026-12-20 07:06:03 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 07:05:43 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:05:10 | Putupaula (Kalu Ganga) | 0.41 | 🟢 Normal | -0.092 |  |
| 2026-12-20 07:04:43 | Katharagama (Menik Ganga) | 0.55 | 🟢 Normal | -0.010 |  |
| 2026-12-20 07:04:38 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:03:58 | Weraganthota (Mahaweli Ganga) | -1.24 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-20 07:03:31 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:03:31 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-20 07:03:21 | Hanwella (Kelani Ganga) | 1.38 | 🟢 Normal | -0.021 |  |
| 2026-12-20 07:03:18 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:03:15 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:03:10 | Peradeniya (Mahaweli Ganga) | 2.28 | 🟢 Normal | -0.091 |  |
| 2026-12-20 07:03:10 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | -0.058 |  |
| 2026-12-20 07:03:09 | Thanthirimale (Malwathu Oya) | 1.95 | 🟢 Normal | -0.002 |  |
| 2026-12-20 07:02:55 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:02:41 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:02:41 | Ellagawa (Kalu Ganga) | 4.74 | 🟢 Normal | -0.036 |  |
| 2026-12-20 07:02:37 | Manampitiya (Mahaweli Ganga) | 2.51 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:02:09 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:01:57 | Magura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:01:40 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:01:30 | Thanamalwila (Kirindi Oya) | 1.04 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-20 07:00:15 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 07:07:33 | Kithulgala (Kelani Ganga) | 1.91 | 🟢 Normal | 0.116 | 🔺 Rising |
| 2026-12-20 07:03:31 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-20 07:21:06 | Padiyathalawa (Maduru Oya) | 1.01 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-20 07:01:30 | Thanamalwila (Kirindi Oya) | 1.04 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-20 07:03:58 | Weraganthota (Mahaweli Ganga) | -1.24 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-20 07:14:56 | Baddegama (Gin Ganga) | 1.23 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-20 07:06:03 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 07:09:40 | Thaldena (Mahaweli Ganga) | 1.10 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-20 07:13:23 | Rathnapura (Kalu Ganga) | 1.24 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-20 07:07:08 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:04:38 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:28:56 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:00:15 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:01:40 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:07:16 | Giriulla (Maha Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:02:41 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:05:43 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:01:57 | Magura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:10:01 | Panadugama (Nilwala Ganga) | 3.82 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:03:31 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:03:15 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:03:18 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:02:55 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:02:37 | Manampitiya (Mahaweli Ganga) | 2.51 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:15:59 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:14:13 | Thalgahagoda (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:02:09 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:03:09 | Thanthirimale (Malwathu Oya) | 1.95 | 🟢 Normal | -0.002 |  |
| 2026-12-20 07:04:43 | Katharagama (Menik Ganga) | 0.55 | 🟢 Normal | -0.010 |  |
| 2026-12-20 07:07:04 | Dunamale (Aththanagalu Oya) | 1.16 | 🟢 Normal | -0.019 |  |
| 2026-12-20 07:03:21 | Hanwella (Kelani Ganga) | 1.38 | 🟢 Normal | -0.021 |  |
| 2026-12-20 07:15:18 | Urawa (Nilwala Ganga) | 1.15 | 🟢 Normal | -0.027 |  |
| 2026-12-20 07:02:41 | Ellagawa (Kalu Ganga) | 4.74 | 🟢 Normal | -0.036 |  |
| 2026-12-20 07:08:10 | Glencourse (Kelani Ganga) | 9.61 | 🟢 Normal | -0.047 |  |
| 2026-12-20 07:03:10 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | -0.058 |  |
| 2026-12-20 07:03:10 | Peradeniya (Mahaweli Ganga) | 2.28 | 🟢 Normal | -0.091 |  |
| 2026-12-20 07:05:10 | Putupaula (Kalu Ganga) | 0.41 | 🟢 Normal | -0.092 |  |
| 2026-12-20 07:08:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.09 | 🟢 Normal | -0.138 |  |
| 2026-12-20 06:08:10 | Pitabeddara (Nilwala Ganga) | 1.32 | 🟢 Normal | -36.000 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)