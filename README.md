# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--26_23:26:52-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **353,455 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **31** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 23:26:52 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:25:16 | Siyambalanduwa (Heda Oya) | 1.47 | 🟢 Normal | -0.014 |  |
| 2026-12-26 23:12:26 | Moragaswewa (Deduru Oya) | 1.18 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 23:08:49 | Giriulla (Maha Oya) | 1.23 | 🟢 Normal | -0.014 |  |
| 2026-12-26 23:07:29 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 23:06:47 | Baddegama (Gin Ganga) | 1.66 | 🟢 Normal | -0.018 |  |
| 2026-12-26 23:05:58 | Dunamale (Aththanagalu Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:05:17 | Katharagama (Menik Ganga) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:05:08 | Glencourse (Kelani Ganga) | 8.90 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-26 23:04:43 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:04:31 | Holombuwa (Kelani Ganga) | 0.53 | 🟢 Normal | -0.011 |  |
| 2026-12-26 23:04:25 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:03:31 | Kithulgala (Kelani Ganga) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:03:18 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 23:03:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.64 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-26 23:02:55 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | -0.050 |  |
| 2026-12-26 23:02:45 | Thalgahagoda (Nilwala Ganga) | 0.83 | 🟢 Normal | -0.019 |  |
| 2026-12-26 23:02:38 | Thawalama (Gin Ganga) | 2.35 | 🟢 Normal | -0.031 |  |
| 2026-12-26 23:02:33 | Rathnapura (Kalu Ganga) | 2.16 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-26 23:02:31 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | -0.027 |  |
| 2026-12-26 23:02:20 | Peradeniya (Mahaweli Ganga) | 2.14 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-26 23:02:16 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:02:13 | Hanwella (Kelani Ganga) | 0.69 | 🟢 Normal | -0.021 |  |
| 2026-12-26 23:01:56 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:01:50 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:01:33 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-26 23:01:30 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:01:26 | Thanamalwila (Kirindi Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:01:26 | Ellagawa (Kalu Ganga) | 4.96 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:00:42 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:00:17 | Manampitiya (Mahaweli Ganga) | 3.27 | 🟡 Alert | -0.081 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 23:00:17 | Manampitiya (Mahaweli Ganga) | 3.27 | 🟡 Alert | -0.081 |  |
| 2026-12-26 18:00:11 | Weraganthota (Mahaweli Ganga) | -0.65 | 🟢 Normal | 0.193 | 🔺 Rising |
| 2026-12-26 23:01:33 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-26 23:05:08 | Glencourse (Kelani Ganga) | 8.90 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-26 23:02:20 | Peradeniya (Mahaweli Ganga) | 2.14 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-26 23:03:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.64 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-26 23:02:33 | Rathnapura (Kalu Ganga) | 2.16 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-26 23:12:26 | Moragaswewa (Deduru Oya) | 1.18 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 17:11:31 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 23:07:29 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 23:03:18 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 23:03:31 | Kithulgala (Kelani Ganga) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:00:42 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:26:52 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:00:49 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:02:16 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:01:26 | Ellagawa (Kalu Ganga) | 4.96 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:01:30 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:01:50 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:05:58 | Dunamale (Aththanagalu Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:05:17 | Katharagama (Menik Ganga) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:04:43 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:02:14 | Thanthirimale (Malwathu Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:04:25 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:01:56 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:01:26 | Thanamalwila (Kirindi Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-26 21:08:30 | Thaldena (Mahaweli Ganga) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-26 23:04:31 | Holombuwa (Kelani Ganga) | 0.53 | 🟢 Normal | -0.011 |  |
| 2026-12-26 23:25:16 | Siyambalanduwa (Heda Oya) | 1.47 | 🟢 Normal | -0.014 |  |
| 2026-12-26 23:08:49 | Giriulla (Maha Oya) | 1.23 | 🟢 Normal | -0.014 |  |
| 2026-12-26 23:06:47 | Baddegama (Gin Ganga) | 1.66 | 🟢 Normal | -0.018 |  |
| 2026-12-26 23:02:45 | Thalgahagoda (Nilwala Ganga) | 0.83 | 🟢 Normal | -0.019 |  |
| 2026-12-26 23:02:13 | Hanwella (Kelani Ganga) | 0.69 | 🟢 Normal | -0.021 |  |
| 2026-12-26 23:02:31 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | -0.027 |  |
| 2026-12-26 22:02:26 | Magura (Kalu Ganga) | 2.02 | 🟢 Normal | -0.030 |  |
| 2026-12-26 23:02:38 | Thawalama (Gin Ganga) | 2.35 | 🟢 Normal | -0.031 |  |
| 2026-12-26 22:03:32 | Panadugama (Nilwala Ganga) | 4.12 | 🟢 Normal | -0.041 |  |
| 2026-12-26 23:02:55 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | -0.050 |  |
| 2026-12-26 22:08:42 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.089 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)