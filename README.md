# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--31_23:24:45-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **357,929 measurements** from **39** stations.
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
| 2026-12-31 23:24:45 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:16:08 | Peradeniya (Mahaweli Ganga) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:14:55 | Peradeniya (Mahaweli Ganga) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:13:34 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:12:04 | Rathnapura (Kalu Ganga) | 1.38 | 🟢 Normal | -0.028 |  |
| 2026-12-31 23:11:28 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:11:08 | Thawalama (Gin Ganga) | 2.23 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-31 23:10:43 | Glencourse (Kelani Ganga) | 9.10 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-31 23:10:42 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.077 |  |
| 2026-12-31 23:08:17 | Baddegama (Gin Ganga) | 1.72 | 🟢 Normal | -0.037 |  |
| 2026-12-31 23:07:51 | Holombuwa (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:06:28 | Hanwella (Kelani Ganga) | 0.73 | 🟢 Normal | -0.037 |  |
| 2026-12-31 23:06:25 | Thaldena (Mahaweli Ganga) | 1.13 | 🟢 Normal | -0.009 |  |
| 2026-12-31 23:06:17 | Magura (Kalu Ganga) | 1.48 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-31 23:06:15 | Giriulla (Maha Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:05:49 | Katharagama (Menik Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:05:35 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:05:02 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:04:44 | Siyambalanduwa (Heda Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:04:36 | Manampitiya (Mahaweli Ganga) | 2.56 | 🟢 Normal | -0.030 |  |
| 2026-12-31 23:04:17 | Badalgama (Maha Oya) | 2.25 | 🟢 Normal | -0.010 |  |
| 2026-12-31 23:03:54 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:03:27 | Horowpothana (Yan Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:03:07 | Moragaswewa (Deduru Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:02:48 | Deraniyagala (Kelani Ganga) | 0.40 | 🟢 Normal | -0.010 |  |
| 2026-12-31 23:02:34 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:02:28 | Dunamale (Aththanagalu Oya) | 1.78 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-31 23:02:05 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-31 23:01:53 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.092 |  |
| 2026-12-31 23:01:44 | Nawalapitiya (Mahaweli Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-31 23:01:20 | Ellagawa (Kalu Ganga) | 4.88 | 🟢 Normal | -0.021 |  |
| 2026-12-31 23:01:06 | Nakkala (Kumbukkan Oya) | 1.67 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-31 23:01:05 | Thanamalwila (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 23:11:08 | Thawalama (Gin Ganga) | 2.23 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-31 23:02:28 | Dunamale (Aththanagalu Oya) | 1.78 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-31 23:10:43 | Glencourse (Kelani Ganga) | 9.10 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-31 23:01:06 | Nakkala (Kumbukkan Oya) | 1.67 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-31 23:06:17 | Magura (Kalu Ganga) | 1.48 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-31 23:02:34 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:05:35 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:03:07 | Moragaswewa (Deduru Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:01:44 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:06:15 | Giriulla (Maha Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:03:27 | Horowpothana (Yan Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:18 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:05:02 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:13:34 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:11:28 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:24:45 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:04:44 | Siyambalanduwa (Heda Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:05:49 | Katharagama (Menik Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:07:51 | Holombuwa (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:18 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:16:08 | Peradeniya (Mahaweli Ganga) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:03:54 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-31 22:24:52 | Thalgahagoda (Nilwala Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:01:05 | Thanamalwila (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:06:25 | Thaldena (Mahaweli Ganga) | 1.13 | 🟢 Normal | -0.009 |  |
| 2026-12-31 23:02:48 | Deraniyagala (Kelani Ganga) | 0.40 | 🟢 Normal | -0.010 |  |
| 2026-12-31 23:01:44 | Nawalapitiya (Mahaweli Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-31 22:06:42 | Panadugama (Nilwala Ganga) | 3.04 | 🟢 Normal | -0.010 |  |
| 2026-12-31 23:02:05 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-31 23:04:17 | Badalgama (Maha Oya) | 2.25 | 🟢 Normal | -0.010 |  |
| 2026-12-31 23:01:20 | Ellagawa (Kalu Ganga) | 4.88 | 🟢 Normal | -0.021 |  |
| 2026-12-31 22:01:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.34 | 🟢 Normal | -0.021 |  |
| 2026-12-31 23:12:04 | Rathnapura (Kalu Ganga) | 1.38 | 🟢 Normal | -0.028 |  |
| 2026-12-31 23:04:36 | Manampitiya (Mahaweli Ganga) | 2.56 | 🟢 Normal | -0.030 |  |
| 2026-12-31 23:08:17 | Baddegama (Gin Ganga) | 1.72 | 🟢 Normal | -0.037 |  |
| 2026-12-31 23:06:28 | Hanwella (Kelani Ganga) | 0.73 | 🟢 Normal | -0.037 |  |
| 2026-12-31 23:10:42 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.077 |  |
| 2026-12-31 23:01:53 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.092 |  |
| 2026-12-31 18:00:51 | Weraganthota (Mahaweli Ganga) | -0.61 | 🟢 Normal | -7.875 |  |

## River Water Level Charts by Station

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)