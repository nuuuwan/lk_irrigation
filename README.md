# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--21_16:19:37-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **348,707 measurements** from **39** stations.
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
| 2026-12-21 16:19:37 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | -0.008 |  |
| 2026-12-21 16:18:15 | Magura (Kalu Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:15:09 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:10:39 | Rathnapura (Kalu Ganga) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-21 16:10:20 | Urawa (Nilwala Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:10:18 | Padiyathalawa (Maduru Oya) | 0.94 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-21 16:08:51 | Panadugama (Nilwala Ganga) | 3.15 | 🟢 Normal | -0.009 |  |
| 2026-12-21 16:08:19 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:07:19 | Pitabeddara (Nilwala Ganga) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-21 16:07:03 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.346 | 🔺 Rising |
| 2026-12-21 16:06:30 | Dunamale (Aththanagalu Oya) | 1.05 | 🟢 Normal | -0.009 |  |
| 2026-12-21 16:06:08 | Manampitiya (Mahaweli Ganga) | 2.40 | 🟢 Normal | -0.009 |  |
| 2026-12-21 16:06:07 | Thanamalwila (Kirindi Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:05:38 | Horowpothana (Yan Oya) | 2.12 | 🟢 Normal | -0.009 |  |
| 2026-12-21 16:05:31 | Weraganthota (Mahaweli Ganga) | -1.59 | 🟢 Normal | -0.009 |  |
| 2026-12-21 16:05:17 | Holombuwa (Kelani Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:05:13 | Baddegama (Gin Ganga) | 1.10 | 🟢 Normal | -0.011 |  |
| 2026-12-21 16:04:40 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.029 |  |
| 2026-12-21 16:04:34 | Thanthirimale (Malwathu Oya) | 1.43 | 🟢 Normal | -0.029 |  |
| 2026-12-21 16:04:15 | Glencourse (Kelani Ganga) | 9.47 | 🟢 Normal | -0.039 |  |
| 2026-12-21 16:04:02 | Putupaula (Kalu Ganga) | 0.37 | 🟢 Normal | -0.040 |  |
| 2026-12-21 16:03:55 | Ellagawa (Kalu Ganga) | 4.61 | 🟢 Normal | -0.010 |  |
| 2026-12-21 16:03:20 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | -0.010 |  |
| 2026-12-21 16:03:13 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:02:56 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | -0.040 |  |
| 2026-12-21 16:02:47 | Hanwella (Kelani Ganga) | 1.16 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 16:02:29 | Peradeniya (Mahaweli Ganga) | 1.92 | 🟢 Normal | -0.031 |  |
| 2026-12-21 16:02:25 | Badalgama (Maha Oya) | 2.51 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:02:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.04 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 16:02:08 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | -0.011 |  |
| 2026-12-21 16:01:55 | Wellawaya (Kirindi Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:01:54 | Moragaswewa (Deduru Oya) | 1.09 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-21 16:01:47 | Siyambalanduwa (Heda Oya) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:01:41 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:01:41 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:01:26 | Moraketiya (Walawe Ganga) | 2.40 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-21 16:01:26 | Thawalama (Gin Ganga) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-12-21 16:01:22 | Nakkala (Kumbukkan Oya) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-21 16:00:20 | Kuda Oya (Kirindi Oya) | 1.46 | 🟢 Normal | 0.020 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-21 16:07:03 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.346 | 🔺 Rising |
| 2026-12-21 16:01:26 | Moraketiya (Walawe Ganga) | 2.40 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-21 16:00:20 | Kuda Oya (Kirindi Oya) | 1.46 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-21 16:01:54 | Moragaswewa (Deduru Oya) | 1.09 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-21 16:10:18 | Padiyathalawa (Maduru Oya) | 0.94 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-21 16:02:47 | Hanwella (Kelani Ganga) | 1.16 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 16:02:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.04 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 16:01:55 | Wellawaya (Kirindi Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:01:41 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:01:41 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:08:19 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:18:15 | Magura (Kalu Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:15:09 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:01:47 | Siyambalanduwa (Heda Oya) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:03:13 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:02:25 | Badalgama (Maha Oya) | 2.51 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:05:17 | Holombuwa (Kelani Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:10:20 | Urawa (Nilwala Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:06:07 | Thanamalwila (Kirindi Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:19:37 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | -0.008 |  |
| 2026-12-21 16:05:38 | Horowpothana (Yan Oya) | 2.12 | 🟢 Normal | -0.009 |  |
| 2026-12-21 16:06:08 | Manampitiya (Mahaweli Ganga) | 2.40 | 🟢 Normal | -0.009 |  |
| 2026-12-21 16:05:31 | Weraganthota (Mahaweli Ganga) | -1.59 | 🟢 Normal | -0.009 |  |
| 2026-12-21 16:08:51 | Panadugama (Nilwala Ganga) | 3.15 | 🟢 Normal | -0.009 |  |
| 2026-12-21 16:06:30 | Dunamale (Aththanagalu Oya) | 1.05 | 🟢 Normal | -0.009 |  |
| 2026-12-21 16:03:55 | Ellagawa (Kalu Ganga) | 4.61 | 🟢 Normal | -0.010 |  |
| 2026-12-21 16:03:20 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | -0.010 |  |
| 2026-12-21 16:10:39 | Rathnapura (Kalu Ganga) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-21 16:01:26 | Thawalama (Gin Ganga) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-12-21 16:07:19 | Pitabeddara (Nilwala Ganga) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-21 16:01:22 | Nakkala (Kumbukkan Oya) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-21 16:05:13 | Baddegama (Gin Ganga) | 1.10 | 🟢 Normal | -0.011 |  |
| 2026-12-21 16:02:08 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | -0.011 |  |
| 2026-12-21 16:04:40 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.029 |  |
| 2026-12-21 16:04:34 | Thanthirimale (Malwathu Oya) | 1.43 | 🟢 Normal | -0.029 |  |
| 2026-12-21 16:02:29 | Peradeniya (Mahaweli Ganga) | 1.92 | 🟢 Normal | -0.031 |  |
| 2026-12-21 16:04:15 | Glencourse (Kelani Ganga) | 9.47 | 🟢 Normal | -0.039 |  |
| 2026-12-21 16:02:56 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | -0.040 |  |
| 2026-12-21 16:04:02 | Putupaula (Kalu Ganga) | 0.37 | 🟢 Normal | -0.040 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)