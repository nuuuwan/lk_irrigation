# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--19_05:25:29-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **346,488 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 05:25:29 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-19 05:14:06 | Holombuwa (Kelani Ganga) | 0.62 | 🟢 Normal | -0.009 |  |
| 2026-12-19 05:10:59 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | -0.018 |  |
| 2026-12-19 05:10:08 | Manampitiya (Mahaweli Ganga) | 2.49 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-19 05:09:53 | Urawa (Nilwala Ganga) | 0.96 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-19 05:08:30 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-19 05:08:27 | Thaldena (Mahaweli Ganga) | 0.84 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-19 05:08:01 | Rathnapura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:07:43 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-19 05:06:51 | Putupaula (Kalu Ganga) | 0.53 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 05:06:18 | Thawalama (Gin Ganga) | 1.52 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 05:06:15 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:06:14 | Baddegama (Gin Ganga) | 1.02 | 🟢 Normal | -0.011 |  |
| 2026-12-19 05:06:12 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:06:08 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-19 05:06:02 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | -0.028 |  |
| 2026-12-19 05:05:01 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:04:55 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 05:04:17 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:04:03 | Panadugama (Nilwala Ganga) | 3.14 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-19 05:03:50 | Badalgama (Maha Oya) | 2.65 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:02:55 | Dunamale (Aththanagalu Oya) | 1.40 | 🟢 Normal | -0.184 |  |
| 2026-12-19 05:02:49 | Moragaswewa (Deduru Oya) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-19 05:02:46 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | -0.021 |  |
| 2026-12-19 05:02:41 | Glencourse (Kelani Ganga) | 9.88 | 🟢 Normal | -0.027 |  |
| 2026-12-19 05:02:35 | Hanwella (Kelani Ganga) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:02:07 | Horowpothana (Yan Oya) | 2.24 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:01:40 | Ellagawa (Kalu Ganga) | 4.86 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:01:26 | Thanamalwila (Kirindi Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:01:23 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.39 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-19 05:01:15 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:01:05 | Nakkala (Kumbukkan Oya) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-19 05:00:42 | Magura (Kalu Ganga) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:00:37 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:00:20 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 05:01:23 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.39 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-18 18:01:35 | Weraganthota (Mahaweli Ganga) | -1.08 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-19 05:08:27 | Thaldena (Mahaweli Ganga) | 0.84 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-19 05:25:29 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-19 05:07:43 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-19 05:09:53 | Urawa (Nilwala Ganga) | 0.96 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-19 05:10:08 | Manampitiya (Mahaweli Ganga) | 2.49 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-19 05:06:08 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-19 05:04:03 | Panadugama (Nilwala Ganga) | 3.14 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-19 05:08:30 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-19 05:04:55 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 05:06:18 | Thawalama (Gin Ganga) | 1.52 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 05:06:51 | Putupaula (Kalu Ganga) | 0.53 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 05:00:37 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:06:15 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:06:12 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:04:17 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:02:07 | Horowpothana (Yan Oya) | 2.24 | 🟢 Normal | 0.000 |  |
| 2026-12-18 18:05:14 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:00:42 | Magura (Kalu Ganga) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:02:35 | Hanwella (Kelani Ganga) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:01:40 | Ellagawa (Kalu Ganga) | 4.86 | 🟢 Normal | 0.000 |  |
| 2026-12-19 04:01:35 | Padiyathalawa (Maduru Oya) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:03:50 | Badalgama (Maha Oya) | 2.65 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:08:01 | Rathnapura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:00:20 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:01:15 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:01:26 | Thanamalwila (Kirindi Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-19 05:14:06 | Holombuwa (Kelani Ganga) | 0.62 | 🟢 Normal | -0.009 |  |
| 2026-12-19 05:02:49 | Moragaswewa (Deduru Oya) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-19 05:01:05 | Nakkala (Kumbukkan Oya) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-18 18:02:23 | Thanthirimale (Malwathu Oya) | 2.07 | 🟢 Normal | -0.010 |  |
| 2026-12-19 05:06:14 | Baddegama (Gin Ganga) | 1.02 | 🟢 Normal | -0.011 |  |
| 2026-12-19 05:10:59 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | -0.018 |  |
| 2026-12-19 05:02:46 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | -0.021 |  |
| 2026-12-19 05:02:41 | Glencourse (Kelani Ganga) | 9.88 | 🟢 Normal | -0.027 |  |
| 2026-12-19 05:06:02 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | -0.028 |  |
| 2026-12-19 04:46:34 | Kithulgala (Kelani Ganga) | 1.64 | 🟢 Normal | -0.108 |  |
| 2026-12-19 05:02:55 | Dunamale (Aththanagalu Oya) | 1.40 | 🟢 Normal | -0.184 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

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

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)