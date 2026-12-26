# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--26_22:27:17-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **353,423 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **34** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 22:27:17 | Giriulla (Maha Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:17:38 | Dunamale (Aththanagalu Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:14:28 | Moragaswewa (Deduru Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:10:24 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-26 22:08:42 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.089 |  |
| 2026-12-26 22:07:31 | Rathnapura (Kalu Ganga) | 2.15 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-26 22:07:27 | Holombuwa (Kelani Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:07:20 | Peradeniya (Mahaweli Ganga) | 2.12 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-26 22:07:08 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.62 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:06:39 | Norwood (Kelani Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:05:58 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.124 | 🔺 Rising |
| 2026-12-26 22:05:43 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:05:29 | Thawalama (Gin Ganga) | 2.38 | 🟢 Normal | -0.010 |  |
| 2026-12-26 22:05:14 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:04:42 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-26 22:04:35 | Glencourse (Kelani Ganga) | 8.87 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-26 22:04:07 | Hanwella (Kelani Ganga) | 0.71 | 🟢 Normal | -0.023 |  |
| 2026-12-26 22:03:32 | Panadugama (Nilwala Ganga) | 4.12 | 🟢 Normal | -0.041 |  |
| 2026-12-26 22:03:24 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:03:19 | Katharagama (Menik Ganga) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:02:49 | Kithulgala (Kelani Ganga) | 1.63 | 🟢 Normal | -0.030 |  |
| 2026-12-26 22:02:48 | Nakkala (Kumbukkan Oya) | 1.67 | 🟢 Normal | -0.019 |  |
| 2026-12-26 22:02:26 | Magura (Kalu Ganga) | 2.02 | 🟢 Normal | -0.030 |  |
| 2026-12-26 22:02:24 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | -0.010 |  |
| 2026-12-26 22:02:21 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:02:00 | Thanamalwila (Kirindi Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:01:28 | Ellagawa (Kalu Ganga) | 4.96 | 🟢 Normal | -0.010 |  |
| 2026-12-26 22:01:10 | Baddegama (Gin Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:00:51 | Manampitiya (Mahaweli Ganga) | 3.35 | 🟡 Alert | -0.031 |  |
| 2026-12-26 22:00:49 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:00:41 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:00:34 | Thalgahagoda (Nilwala Ganga) | 0.85 | 🟢 Normal | -0.042 |  |
| 2026-12-26 22:00:22 | Siyambalanduwa (Heda Oya) | 1.49 | 🟢 Normal | -0.040 |  |
| 2026-12-26 21:58:21 | Baddegama (Gin Ganga) | 1.68 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 22:00:51 | Manampitiya (Mahaweli Ganga) | 3.35 | 🟡 Alert | -0.031 |  |
| 2026-12-26 18:00:11 | Weraganthota (Mahaweli Ganga) | -0.65 | 🟢 Normal | 0.193 | 🔺 Rising |
| 2026-12-26 22:05:58 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.124 | 🔺 Rising |
| 2026-12-26 22:07:31 | Rathnapura (Kalu Ganga) | 2.15 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-26 22:04:35 | Glencourse (Kelani Ganga) | 8.87 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-26 22:07:20 | Peradeniya (Mahaweli Ganga) | 2.12 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-26 17:11:31 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 22:00:41 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:14:28 | Moragaswewa (Deduru Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-26 21:01:24 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-26 21:02:03 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:27:17 | Giriulla (Maha Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:00:49 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:06:39 | Norwood (Kelani Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:02:21 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:01:10 | Baddegama (Gin Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:03:24 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:05:43 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:17:38 | Dunamale (Aththanagalu Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:03:19 | Katharagama (Menik Ganga) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:05:14 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:07:27 | Holombuwa (Kelani Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:02:14 | Thanthirimale (Malwathu Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:02:00 | Thanamalwila (Kirindi Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:07:08 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.62 | 🟢 Normal | 0.000 |  |
| 2026-12-26 22:10:24 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-26 22:05:29 | Thawalama (Gin Ganga) | 2.38 | 🟢 Normal | -0.010 |  |
| 2026-12-26 22:02:24 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | -0.010 |  |
| 2026-12-26 22:01:28 | Ellagawa (Kalu Ganga) | 4.96 | 🟢 Normal | -0.010 |  |
| 2026-12-26 22:04:42 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-26 21:08:30 | Thaldena (Mahaweli Ganga) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-26 22:02:48 | Nakkala (Kumbukkan Oya) | 1.67 | 🟢 Normal | -0.019 |  |
| 2026-12-26 22:04:07 | Hanwella (Kelani Ganga) | 0.71 | 🟢 Normal | -0.023 |  |
| 2026-12-26 22:02:26 | Magura (Kalu Ganga) | 2.02 | 🟢 Normal | -0.030 |  |
| 2026-12-26 22:02:49 | Kithulgala (Kelani Ganga) | 1.63 | 🟢 Normal | -0.030 |  |
| 2026-12-26 22:00:22 | Siyambalanduwa (Heda Oya) | 1.49 | 🟢 Normal | -0.040 |  |
| 2026-12-26 22:03:32 | Panadugama (Nilwala Ganga) | 4.12 | 🟢 Normal | -0.041 |  |
| 2026-12-26 22:00:34 | Thalgahagoda (Nilwala Ganga) | 0.85 | 🟢 Normal | -0.042 |  |
| 2026-12-26 22:08:42 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.089 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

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

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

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

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)