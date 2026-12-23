# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--23_19:27:17-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **350,621 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 19:27:17 | Thalgahagoda (Nilwala Ganga) | 0.61 | 🟢 Normal | -0.037 |  |
| 2026-12-23 19:18:31 | Panadugama (Nilwala Ganga) | 3.59 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-23 19:16:30 | Thawalama (Gin Ganga) | 1.66 | 🟢 Normal | 0.140 | 🔺 Rising |
| 2026-12-23 19:14:55 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | -0.013 |  |
| 2026-12-23 19:12:57 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:10:02 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:09:48 | Urawa (Nilwala Ganga) | 0.91 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-23 19:08:01 | Baddegama (Gin Ganga) | 1.46 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-23 19:06:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.17 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-23 19:06:25 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | -0.076 |  |
| 2026-12-23 19:06:17 | Padiyathalawa (Maduru Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:06:06 | Badalgama (Maha Oya) | 2.37 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:06:05 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:05:42 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:05:09 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:04:45 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:04:15 | Pitabeddara (Nilwala Ganga) | 1.29 | 🟢 Normal | 0.120 | 🔺 Rising |
| 2026-12-23 19:03:53 | Peradeniya (Mahaweli Ganga) | 1.88 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-23 19:03:49 | Hanwella (Kelani Ganga) | 0.90 | 🟢 Normal | -0.029 |  |
| 2026-12-23 19:03:40 | Ellagawa (Kalu Ganga) | 4.46 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:02:50 | Dunamale (Aththanagalu Oya) | 1.18 | 🟢 Normal | -0.081 |  |
| 2026-12-23 19:02:39 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.030 |  |
| 2026-12-23 19:02:29 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:02:23 | Putupaula (Kalu Ganga) | 0.44 | 🟢 Normal | -0.030 |  |
| 2026-12-23 19:02:10 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.192 | 🔺 Rising |
| 2026-12-23 19:02:10 | Moragaswewa (Deduru Oya) | 0.70 | 🟢 Normal | -0.020 |  |
| 2026-12-23 19:02:00 | Siyambalanduwa (Heda Oya) | 0.75 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-23 19:01:59 | Rathnapura (Kalu Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:01:58 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:01:58 | Magura (Kalu Ganga) | 1.71 | 🟢 Normal | 0.139 | 🔺 Rising |
| 2026-12-23 19:01:49 | Manampitiya (Mahaweli Ganga) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:01:36 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:01:30 | Nakkala (Kumbukkan Oya) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-23 19:01:14 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:00:50 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:00:13 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 19:02:10 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.192 | 🔺 Rising |
| 2026-12-23 19:16:30 | Thawalama (Gin Ganga) | 1.66 | 🟢 Normal | 0.140 | 🔺 Rising |
| 2026-12-23 19:01:58 | Magura (Kalu Ganga) | 1.71 | 🟢 Normal | 0.139 | 🔺 Rising |
| 2026-12-23 19:04:15 | Pitabeddara (Nilwala Ganga) | 1.29 | 🟢 Normal | 0.120 | 🔺 Rising |
| 2026-12-23 19:08:01 | Baddegama (Gin Ganga) | 1.46 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-23 19:03:53 | Peradeniya (Mahaweli Ganga) | 1.88 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-23 19:09:48 | Urawa (Nilwala Ganga) | 0.91 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-23 19:06:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.17 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-23 19:18:31 | Panadugama (Nilwala Ganga) | 3.59 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-23 19:02:00 | Siyambalanduwa (Heda Oya) | 0.75 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-23 18:04:10 | Weraganthota (Mahaweli Ganga) | -1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:00:13 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:05:42 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:01:36 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:02:29 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:03:13 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:12:57 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:03:40 | Ellagawa (Kalu Ganga) | 4.46 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:06:17 | Padiyathalawa (Maduru Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:05:09 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:01:58 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:10:02 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:06:05 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:06:06 | Badalgama (Maha Oya) | 2.37 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:04:45 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:01:49 | Manampitiya (Mahaweli Ganga) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:01:59 | Rathnapura (Kalu Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:01:14 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:00:50 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:01:30 | Nakkala (Kumbukkan Oya) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-23 19:14:55 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | -0.013 |  |
| 2026-12-23 18:03:18 | Thanthirimale (Malwathu Oya) | 1.30 | 🟢 Normal | -0.020 |  |
| 2026-12-23 19:02:10 | Moragaswewa (Deduru Oya) | 0.70 | 🟢 Normal | -0.020 |  |
| 2026-12-23 19:03:49 | Hanwella (Kelani Ganga) | 0.90 | 🟢 Normal | -0.029 |  |
| 2026-12-23 19:02:23 | Putupaula (Kalu Ganga) | 0.44 | 🟢 Normal | -0.030 |  |
| 2026-12-23 19:02:39 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.030 |  |
| 2026-12-23 19:27:17 | Thalgahagoda (Nilwala Ganga) | 0.61 | 🟢 Normal | -0.037 |  |
| 2026-12-23 19:06:25 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | -0.076 |  |
| 2026-12-23 19:02:50 | Dunamale (Aththanagalu Oya) | 1.18 | 🟢 Normal | -0.081 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)