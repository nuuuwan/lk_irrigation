# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--12_19:26:56-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **340,753 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 19:26:56 | Magura (Kalu Ganga) | 1.54 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-12 19:22:34 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.19 | 🟢 Normal | -0.007 |  |
| 2026-12-12 19:15:50 | Kithulgala (Kelani Ganga) | 2.10 | 🟢 Normal | 0.305 | 🔺 Rising |
| 2026-12-12 19:15:17 | Baddegama (Gin Ganga) | 1.24 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-12 19:14:11 | Thawalama (Gin Ganga) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:13:16 | Thawalama (Gin Ganga) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:12:30 | Putupaula (Kalu Ganga) | 0.68 | 🟢 Normal | -0.025 |  |
| 2026-12-12 19:09:30 | Ellagawa (Kalu Ganga) | 5.15 | 🟢 Normal | 0.132 | 🔺 Rising |
| 2026-12-12 19:09:06 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:09:06 | Glencourse (Kelani Ganga) | 10.31 | 🟢 Normal | 0.491 | 🔺 Rising |
| 2026-12-12 19:08:56 | Thaldena (Mahaweli Ganga) | 1.48 | 🟢 Normal | 0.204 | 🔺 Rising |
| 2026-12-12 19:08:54 | Horowpothana (Yan Oya) | 2.46 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:07:06 | Rathnapura (Kalu Ganga) | 2.45 | 🟢 Normal | 0.537 | 🔺 Rising |
| 2026-12-12 19:06:54 | Holombuwa (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:06:49 | Badalgama (Maha Oya) | 2.94 | 🟢 Normal | -0.019 |  |
| 2026-12-12 19:06:39 | Deraniyagala (Kelani Ganga) | 0.89 | 🟢 Normal | 0.333 | 🔺 Rising |
| 2026-12-12 19:06:38 | Hanwella (Kelani Ganga) | 1.56 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-12 19:04:20 | Katharagama (Menik Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:04:05 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.097 |  |
| 2026-12-12 19:04:04 | Moragaswewa (Deduru Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:03:43 | Peradeniya (Mahaweli Ganga) | 3.40 | 🟢 Normal | -0.049 |  |
| 2026-12-12 19:03:40 | Dunamale (Aththanagalu Oya) | 1.30 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 19:03:37 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:03:05 | Padiyathalawa (Maduru Oya) | 2.45 | 🟢 Normal | 1.312 | 🔺 Rising |
| 2026-12-12 19:02:41 | Siyambalanduwa (Heda Oya) | 1.73 | 🟢 Normal | -0.010 |  |
| 2026-12-12 19:02:31 | Giriulla (Maha Oya) | 1.71 | 🟢 Normal | -0.010 |  |
| 2026-12-12 19:02:26 | Panadugama (Nilwala Ganga) | 3.39 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-12 19:02:23 | Thanamalwila (Kirindi Oya) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-12 19:02:10 | Moragaswewa (Deduru Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:01:58 | Manampitiya (Mahaweli Ganga) | 3.00 | 🟡 Alert | -0.051 |  |
| 2026-12-12 19:01:55 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:01:48 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-12 19:01:18 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-12 19:01:15 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:00:53 | Nakkala (Kumbukkan Oya) | 2.15 | 🟢 Normal | -0.053 |  |
| 2026-12-12 19:00:27 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-12 19:00:14 | Wellawaya (Kirindi Oya) | 1.06 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 19:01:58 | Manampitiya (Mahaweli Ganga) | 3.00 | 🟡 Alert | -0.051 |  |
| 2026-12-12 18:00:44 | Thanthirimale (Malwathu Oya) | 6.00 | 🟡 Alert | -0.071 |  |
| 2026-12-12 19:03:05 | Padiyathalawa (Maduru Oya) | 2.45 | 🟢 Normal | 1.312 | 🔺 Rising |
| 2026-12-12 19:07:06 | Rathnapura (Kalu Ganga) | 2.45 | 🟢 Normal | 0.537 | 🔺 Rising |
| 2026-12-12 19:09:06 | Glencourse (Kelani Ganga) | 10.31 | 🟢 Normal | 0.491 | 🔺 Rising |
| 2026-12-12 19:06:39 | Deraniyagala (Kelani Ganga) | 0.89 | 🟢 Normal | 0.333 | 🔺 Rising |
| 2026-12-12 19:15:50 | Kithulgala (Kelani Ganga) | 2.10 | 🟢 Normal | 0.305 | 🔺 Rising |
| 2026-12-12 19:08:56 | Thaldena (Mahaweli Ganga) | 1.48 | 🟢 Normal | 0.204 | 🔺 Rising |
| 2026-12-12 19:09:30 | Ellagawa (Kalu Ganga) | 5.15 | 🟢 Normal | 0.132 | 🔺 Rising |
| 2026-12-12 19:01:48 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-12 18:00:09 | Thalgahagoda (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-12 19:06:38 | Hanwella (Kelani Ganga) | 1.56 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-12 19:01:18 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-12 19:02:26 | Panadugama (Nilwala Ganga) | 3.39 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-12 19:26:56 | Magura (Kalu Ganga) | 1.54 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-12 19:03:40 | Dunamale (Aththanagalu Oya) | 1.30 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 19:15:17 | Baddegama (Gin Ganga) | 1.24 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-12 19:00:27 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-12 18:06:44 | Weraganthota (Mahaweli Ganga) | -0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:04:04 | Moragaswewa (Deduru Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:01:55 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:08:54 | Horowpothana (Yan Oya) | 2.46 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:02:42 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:03:37 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:04:20 | Katharagama (Menik Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:06:54 | Holombuwa (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:14:11 | Thawalama (Gin Ganga) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:09:06 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:01:15 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:22:34 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.19 | 🟢 Normal | -0.007 |  |
| 2026-12-12 19:02:41 | Siyambalanduwa (Heda Oya) | 1.73 | 🟢 Normal | -0.010 |  |
| 2026-12-12 19:02:31 | Giriulla (Maha Oya) | 1.71 | 🟢 Normal | -0.010 |  |
| 2026-12-12 19:02:23 | Thanamalwila (Kirindi Oya) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-12 19:00:14 | Wellawaya (Kirindi Oya) | 1.06 | 🟢 Normal | -0.010 |  |
| 2026-12-12 19:06:49 | Badalgama (Maha Oya) | 2.94 | 🟢 Normal | -0.019 |  |
| 2026-12-12 19:12:30 | Putupaula (Kalu Ganga) | 0.68 | 🟢 Normal | -0.025 |  |
| 2026-12-12 19:03:43 | Peradeniya (Mahaweli Ganga) | 3.40 | 🟢 Normal | -0.049 |  |
| 2026-12-12 19:00:53 | Nakkala (Kumbukkan Oya) | 2.15 | 🟢 Normal | -0.053 |  |
| 2026-12-12 19:04:05 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.097 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)