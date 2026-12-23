# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--23_16:32:05-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **350,507 measurements** from **39** stations.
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
| 2026-12-23 16:32:05 | Baddegama (Gin Ganga) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:08:39 | Putupaula (Kalu Ganga) | 0.56 | 🟢 Normal | -0.019 |  |
| 2026-12-23 16:08:16 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | -0.019 |  |
| 2026-12-23 16:08:15 | Thalgahagoda (Nilwala Ganga) | 0.69 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-23 16:08:06 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:07:48 | Magura (Kalu Ganga) | 1.40 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-23 16:07:31 | Ellagawa (Kalu Ganga) | 4.46 | 🟢 Normal | -0.009 |  |
| 2026-12-23 16:07:07 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-23 16:06:33 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.070 |  |
| 2026-12-23 16:06:25 | Badalgama (Maha Oya) | 2.37 | 🟢 Normal | -0.010 |  |
| 2026-12-23 16:06:13 | Thawalama (Gin Ganga) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:06:04 | Padiyathalawa (Maduru Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:05:51 | Glencourse (Kelani Ganga) | 9.17 | 🟢 Normal | -0.020 |  |
| 2026-12-23 16:05:47 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | -0.009 |  |
| 2026-12-23 16:05:25 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-23 16:05:07 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:04:59 | Thanthirimale (Malwathu Oya) | 1.33 | 🟢 Normal | -0.009 |  |
| 2026-12-23 16:04:54 | Rathnapura (Kalu Ganga) | 1.02 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-23 16:04:21 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:04:07 | Hanwella (Kelani Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:04:02 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | -0.019 |  |
| 2026-12-23 16:03:57 | Panadugama (Nilwala Ganga) | 3.64 | 🟢 Normal | -0.025 |  |
| 2026-12-23 16:03:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.17 | 🟢 Normal | -0.010 |  |
| 2026-12-23 16:03:04 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:02:51 | Moragaswewa (Deduru Oya) | 0.77 | 🟢 Normal | -0.042 |  |
| 2026-12-23 16:02:46 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | -0.010 |  |
| 2026-12-23 16:02:46 | Manampitiya (Mahaweli Ganga) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:02:30 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | -0.010 |  |
| 2026-12-23 16:02:08 | Deraniyagala (Kelani Ganga) | 0.44 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 16:01:51 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:01:44 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:01:43 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | -0.010 |  |
| 2026-12-23 16:01:40 | Peradeniya (Mahaweli Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:01:12 | Horowpothana (Yan Oya) | 2.18 | 🟢 Normal | -0.010 |  |
| 2026-12-23 16:01:10 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-23 16:01:07 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:01:03 | Nakkala (Kumbukkan Oya) | 1.05 | 🟢 Normal | -0.010 |  |
| 2026-12-23 16:00:49 | Weraganthota (Mahaweli Ganga) | -1.68 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 16:00:05 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 16:04:54 | Rathnapura (Kalu Ganga) | 1.02 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-23 16:05:25 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-23 16:07:48 | Magura (Kalu Ganga) | 1.40 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-23 16:08:15 | Thalgahagoda (Nilwala Ganga) | 0.69 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-23 16:02:08 | Deraniyagala (Kelani Ganga) | 0.44 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 16:00:49 | Weraganthota (Mahaweli Ganga) | -1.68 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 16:07:07 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-23 16:01:51 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:04:21 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:05:07 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:08:06 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:04:07 | Hanwella (Kelani Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:32:05 | Baddegama (Gin Ganga) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:06:04 | Padiyathalawa (Maduru Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:01:44 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:00:05 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:03:04 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:02:46 | Manampitiya (Mahaweli Ganga) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:06:13 | Thawalama (Gin Ganga) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:01:40 | Peradeniya (Mahaweli Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:01:07 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:07:31 | Ellagawa (Kalu Ganga) | 4.46 | 🟢 Normal | -0.009 |  |
| 2026-12-23 16:05:47 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | -0.009 |  |
| 2026-12-23 16:04:59 | Thanthirimale (Malwathu Oya) | 1.33 | 🟢 Normal | -0.009 |  |
| 2026-12-23 16:06:25 | Badalgama (Maha Oya) | 2.37 | 🟢 Normal | -0.010 |  |
| 2026-12-23 16:01:12 | Horowpothana (Yan Oya) | 2.18 | 🟢 Normal | -0.010 |  |
| 2026-12-23 16:02:30 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | -0.010 |  |
| 2026-12-23 16:01:10 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-23 16:02:46 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | -0.010 |  |
| 2026-12-23 16:03:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.17 | 🟢 Normal | -0.010 |  |
| 2026-12-23 16:01:03 | Nakkala (Kumbukkan Oya) | 1.05 | 🟢 Normal | -0.010 |  |
| 2026-12-23 16:01:43 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | -0.010 |  |
| 2026-12-23 16:08:39 | Putupaula (Kalu Ganga) | 0.56 | 🟢 Normal | -0.019 |  |
| 2026-12-23 16:08:16 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | -0.019 |  |
| 2026-12-23 16:04:02 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | -0.019 |  |
| 2026-12-23 16:05:51 | Glencourse (Kelani Ganga) | 9.17 | 🟢 Normal | -0.020 |  |
| 2026-12-23 16:03:57 | Panadugama (Nilwala Ganga) | 3.64 | 🟢 Normal | -0.025 |  |
| 2026-12-23 16:02:51 | Moragaswewa (Deduru Oya) | 0.77 | 🟢 Normal | -0.042 |  |
| 2026-12-23 16:06:33 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.070 |  |

## River Water Level Charts by Station

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)