# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--21_22:33:13-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **348,930 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **34** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-21 22:33:13 | Panadugama (Nilwala Ganga) | 3.12 | 🟢 Normal | -0.007 |  |
| 2026-12-21 22:22:46 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-21 22:12:35 | Holombuwa (Kelani Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:11:47 | Baddegama (Gin Ganga) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:11:25 | Urawa (Nilwala Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:08:33 | Kithulgala (Kelani Ganga) | 1.62 | 🟢 Normal | -0.039 |  |
| 2026-12-21 22:06:31 | Thalgahagoda (Nilwala Ganga) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:06:28 | Nakkala (Kumbukkan Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:06:23 | Thawalama (Gin Ganga) | 1.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 22:05:52 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-21 22:05:33 | Dunamale (Aththanagalu Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:05:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:04:42 | Padiyathalawa (Maduru Oya) | 1.99 | 🟢 Normal | 0.914 | 🔺 Rising |
| 2026-12-21 22:04:11 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:04:08 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | -0.282 |  |
| 2026-12-21 22:04:04 | Deraniyagala (Kelani Ganga) | 0.46 | 🟢 Normal | -0.069 |  |
| 2026-12-21 22:03:51 | Giriulla (Maha Oya) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-21 22:03:36 | Thanamalwila (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:03:27 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:03:25 | Badalgama (Maha Oya) | 2.49 | 🟢 Normal | -0.010 |  |
| 2026-12-21 22:02:56 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:02:53 | Siyambalanduwa (Heda Oya) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:02:47 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:02:35 | Ellagawa (Kalu Ganga) | 4.58 | 🟢 Normal | -0.011 |  |
| 2026-12-21 22:02:33 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.010 |  |
| 2026-12-21 22:02:22 | Kuda Oya (Kirindi Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:02:10 | Hanwella (Kelani Ganga) | 1.13 | 🟢 Normal | -0.021 |  |
| 2026-12-21 22:01:55 | Glencourse (Kelani Ganga) | 9.27 | 🟢 Normal | -0.054 |  |
| 2026-12-21 22:01:26 | Peradeniya (Mahaweli Ganga) | 2.39 | 🟢 Normal | -0.010 |  |
| 2026-12-21 22:01:21 | Moragaswewa (Deduru Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:01:11 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:00:50 | Manampitiya (Mahaweli Ganga) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:00:35 | Magura (Kalu Ganga) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-21 22:00:19 | Nawalapitiya (Mahaweli Ganga) | 1.04 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-21 22:04:42 | Padiyathalawa (Maduru Oya) | 1.99 | 🟢 Normal | 0.914 | 🔺 Rising |
| 2026-12-21 22:05:52 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-21 22:22:46 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-21 22:06:23 | Thawalama (Gin Ganga) | 1.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 22:02:47 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:06:28 | Nakkala (Kumbukkan Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:01:21 | Moragaswewa (Deduru Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:01:11 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-21 21:12:57 | Horowpothana (Yan Oya) | 2.12 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:04:54 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:04:11 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:11:47 | Baddegama (Gin Ganga) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:02:53 | Siyambalanduwa (Heda Oya) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:05:33 | Dunamale (Aththanagalu Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-21 21:01:45 | Thaldena (Mahaweli Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:02:56 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:12:35 | Holombuwa (Kelani Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:00:50 | Manampitiya (Mahaweli Ganga) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-21 21:05:40 | Rathnapura (Kalu Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:11:25 | Urawa (Nilwala Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:06:31 | Thalgahagoda (Nilwala Ganga) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:02:22 | Kuda Oya (Kirindi Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:03:36 | Thanamalwila (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:05:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-21 22:33:13 | Panadugama (Nilwala Ganga) | 3.12 | 🟢 Normal | -0.007 |  |
| 2026-12-21 22:03:25 | Badalgama (Maha Oya) | 2.49 | 🟢 Normal | -0.010 |  |
| 2026-12-21 22:03:51 | Giriulla (Maha Oya) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-21 22:01:26 | Peradeniya (Mahaweli Ganga) | 2.39 | 🟢 Normal | -0.010 |  |
| 2026-12-21 22:00:35 | Magura (Kalu Ganga) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-21 22:00:19 | Nawalapitiya (Mahaweli Ganga) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-21 22:02:33 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.010 |  |
| 2026-12-21 22:02:35 | Ellagawa (Kalu Ganga) | 4.58 | 🟢 Normal | -0.011 |  |
| 2026-12-21 18:02:26 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | -0.020 |  |
| 2026-12-21 22:02:10 | Hanwella (Kelani Ganga) | 1.13 | 🟢 Normal | -0.021 |  |
| 2026-12-21 22:08:33 | Kithulgala (Kelani Ganga) | 1.62 | 🟢 Normal | -0.039 |  |
| 2026-12-21 18:03:03 | Weraganthota (Mahaweli Ganga) | -1.62 | 🟢 Normal | -0.041 |  |
| 2026-12-21 22:01:55 | Glencourse (Kelani Ganga) | 9.27 | 🟢 Normal | -0.054 |  |
| 2026-12-21 22:04:04 | Deraniyagala (Kelani Ganga) | 0.46 | 🟢 Normal | -0.069 |  |
| 2026-12-21 22:04:08 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | -0.282 |  |

## River Water Level Charts by Station

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)