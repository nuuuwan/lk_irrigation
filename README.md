# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--20_13:28:29-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **347,699 measurements** from **39** stations.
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
| 2026-12-20 13:28:29 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | -0.007 |  |
| 2026-12-20 13:26:58 | Pitabeddara (Nilwala Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:19:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.86 | 🟢 Normal | -0.008 |  |
| 2026-12-20 13:19:01 | Panadugama (Nilwala Ganga) | 3.70 | 🟢 Normal | -0.024 |  |
| 2026-12-20 13:13:02 | Magura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:12:19 | Urawa (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.018 |  |
| 2026-12-20 13:11:14 | Thalgahagoda (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:11:08 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | -0.034 |  |
| 2026-12-20 13:08:56 | Kithulgala (Kelani Ganga) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:08:44 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | -0.046 |  |
| 2026-12-20 13:06:25 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:05:56 | Glencourse (Kelani Ganga) | 9.56 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-20 13:05:49 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.064 |  |
| 2026-12-20 13:05:34 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:05:14 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-20 13:04:43 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-20 13:04:32 | Rathnapura (Kalu Ganga) | 1.20 | 🟢 Normal | -0.021 |  |
| 2026-12-20 13:04:22 | Giriulla (Maha Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:03:36 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:03:34 | Thanthirimale (Malwathu Oya) | 1.92 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:03:26 | Baddegama (Gin Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:03:23 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 13:03:18 | Putupaula (Kalu Ganga) | 0.49 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 13:03:11 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:02:54 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:02:47 | Hanwella (Kelani Ganga) | 1.30 | 🟢 Normal | -0.010 |  |
| 2026-12-20 13:02:31 | Weraganthota (Mahaweli Ganga) | -1.02 | 🟢 Normal | -0.089 |  |
| 2026-12-20 13:02:29 | Ellagawa (Kalu Ganga) | 4.71 | 🟢 Normal | -0.010 |  |
| 2026-12-20 13:02:25 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-20 13:02:21 | Katharagama (Menik Ganga) | 0.52 | 🟢 Normal | -0.010 |  |
| 2026-12-20 13:02:13 | Nakkala (Kumbukkan Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:01:55 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:01:43 | Nawalapitiya (Mahaweli Ganga) | 1.06 | 🟢 Normal | -0.010 |  |
| 2026-12-20 13:01:27 | Holombuwa (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:01:25 | Manampitiya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:01:20 | Thanamalwila (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:01:11 | Peradeniya (Mahaweli Ganga) | 2.28 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:01:08 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:00:55 | Dunamale (Aththanagalu Oya) | 1.15 | 🟢 Normal | -0.012 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 13:02:25 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-20 13:05:56 | Glencourse (Kelani Ganga) | 9.56 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-20 13:03:18 | Putupaula (Kalu Ganga) | 0.49 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 13:03:23 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 13:05:14 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-20 13:08:56 | Kithulgala (Kelani Ganga) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:02:54 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:02:13 | Nakkala (Kumbukkan Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:01:55 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:04:22 | Giriulla (Maha Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:03:11 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:13:02 | Magura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:26:58 | Pitabeddara (Nilwala Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:03:26 | Baddegama (Gin Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:06:25 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:01:08 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:05:34 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:01:27 | Holombuwa (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:01:25 | Manampitiya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:03:34 | Thanthirimale (Malwathu Oya) | 1.92 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:01:11 | Peradeniya (Mahaweli Ganga) | 2.28 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:11:14 | Thalgahagoda (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:03:36 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:01:20 | Thanamalwila (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-20 13:28:29 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | -0.007 |  |
| 2026-12-20 13:19:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.86 | 🟢 Normal | -0.008 |  |
| 2026-12-20 13:01:43 | Nawalapitiya (Mahaweli Ganga) | 1.06 | 🟢 Normal | -0.010 |  |
| 2026-12-20 13:04:43 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-20 13:02:47 | Hanwella (Kelani Ganga) | 1.30 | 🟢 Normal | -0.010 |  |
| 2026-12-20 13:02:21 | Katharagama (Menik Ganga) | 0.52 | 🟢 Normal | -0.010 |  |
| 2026-12-20 13:02:29 | Ellagawa (Kalu Ganga) | 4.71 | 🟢 Normal | -0.010 |  |
| 2026-12-20 13:00:55 | Dunamale (Aththanagalu Oya) | 1.15 | 🟢 Normal | -0.012 |  |
| 2026-12-20 13:12:19 | Urawa (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.018 |  |
| 2026-12-20 13:04:32 | Rathnapura (Kalu Ganga) | 1.20 | 🟢 Normal | -0.021 |  |
| 2026-12-20 13:19:01 | Panadugama (Nilwala Ganga) | 3.70 | 🟢 Normal | -0.024 |  |
| 2026-12-20 13:11:08 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | -0.034 |  |
| 2026-12-20 13:08:44 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | -0.046 |  |
| 2026-12-20 13:05:49 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.064 |  |
| 2026-12-20 13:02:31 | Weraganthota (Mahaweli Ganga) | -1.02 | 🟢 Normal | -0.089 |  |

## River Water Level Charts by Station

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)