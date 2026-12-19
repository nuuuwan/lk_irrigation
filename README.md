# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--19_22:17:18-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **347,141 measurements** from **39** stations.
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
| 2026-12-19 22:17:18 | Glencourse (Kelani Ganga) | 9.57 | 🟢 Normal | -0.017 |  |
| 2026-12-19 22:11:37 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:11:35 | Moragaswewa (Deduru Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:10:48 | Pitabeddara (Nilwala Ganga) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:08:57 | Nawalapitiya (Mahaweli Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:08:44 | Magura (Kalu Ganga) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:07:55 | Baddegama (Gin Ganga) | 1.12 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-19 22:07:16 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-19 22:06:57 | Thalgahagoda (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-19 22:06:49 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:06:18 | Dunamale (Aththanagalu Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:06:09 | Thawalama (Gin Ganga) | 1.72 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-19 22:05:59 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-19 22:05:54 | Padiyathalawa (Maduru Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:05:53 | Giriulla (Maha Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:05:47 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.029 |  |
| 2026-12-19 22:05:37 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:05:20 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | -0.052 |  |
| 2026-12-19 22:05:05 | Panadugama (Nilwala Ganga) | 3.79 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 22:04:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.04 | 🟢 Normal | -0.019 |  |
| 2026-12-19 22:04:47 | Manampitiya (Mahaweli Ganga) | 2.50 | 🟢 Normal | -0.019 |  |
| 2026-12-19 22:04:15 | Urawa (Nilwala Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:04:01 | Putupaula (Kalu Ganga) | 0.54 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-19 22:03:34 | Badalgama (Maha Oya) | 2.63 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:03:27 | Nakkala (Kumbukkan Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:02:58 | Thanamalwila (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:02:37 | Ellagawa (Kalu Ganga) | 4.76 | 🟢 Normal | -0.005 |  |
| 2026-12-19 22:02:35 | Hanwella (Kelani Ganga) | 1.30 | 🟢 Normal | -0.030 |  |
| 2026-12-19 22:02:34 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 22:02:29 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | -0.051 |  |
| 2026-12-19 22:02:10 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:01:47 | Kuda Oya (Kirindi Oya) | 1.48 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 22:01:29 | Peradeniya (Mahaweli Ganga) | 2.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 22:01:22 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:00:56 | Siyambalanduwa (Heda Oya) | 0.89 | 🟢 Normal | 0.010 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 22:06:09 | Thawalama (Gin Ganga) | 1.72 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-19 22:06:57 | Thalgahagoda (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-19 22:05:59 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-19 22:04:01 | Putupaula (Kalu Ganga) | 0.54 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-19 22:01:29 | Peradeniya (Mahaweli Ganga) | 2.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 22:02:34 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 22:01:47 | Kuda Oya (Kirindi Oya) | 1.48 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 22:05:05 | Panadugama (Nilwala Ganga) | 3.79 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 22:00:56 | Siyambalanduwa (Heda Oya) | 0.89 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 22:07:55 | Baddegama (Gin Ganga) | 1.12 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-19 22:07:16 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-19 22:03:27 | Nakkala (Kumbukkan Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:11:35 | Moragaswewa (Deduru Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:08:57 | Nawalapitiya (Mahaweli Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:01:22 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:05:53 | Giriulla (Maha Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-19 18:02:26 | Galgamuwa (Mee Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:08:44 | Magura (Kalu Ganga) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:10:48 | Pitabeddara (Nilwala Ganga) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:08:51 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:05:54 | Padiyathalawa (Maduru Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:02:10 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:06:18 | Dunamale (Aththanagalu Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:06:49 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:03:34 | Badalgama (Maha Oya) | 2.63 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:11:37 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:04:15 | Urawa (Nilwala Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:02:58 | Thanamalwila (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-19 22:02:37 | Ellagawa (Kalu Ganga) | 4.76 | 🟢 Normal | -0.005 |  |
| 2026-12-19 20:04:11 | Horowpothana (Yan Oya) | 2.16 | 🟢 Normal | -0.010 |  |
| 2026-12-19 18:01:47 | Thanthirimale (Malwathu Oya) | 1.97 | 🟢 Normal | -0.010 |  |
| 2026-12-19 22:17:18 | Glencourse (Kelani Ganga) | 9.57 | 🟢 Normal | -0.017 |  |
| 2026-12-19 22:04:47 | Manampitiya (Mahaweli Ganga) | 2.50 | 🟢 Normal | -0.019 |  |
| 2026-12-19 22:04:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.04 | 🟢 Normal | -0.019 |  |
| 2026-12-19 22:05:47 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.029 |  |
| 2026-12-19 22:02:35 | Hanwella (Kelani Ganga) | 1.30 | 🟢 Normal | -0.030 |  |
| 2026-12-19 22:02:29 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | -0.051 |  |
| 2026-12-19 22:05:20 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | -0.052 |  |
| 2026-12-19 18:00:09 | Weraganthota (Mahaweli Ganga) | -1.13 | 🟢 Normal | -0.073 |  |

## River Water Level Charts by Station

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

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

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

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

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)