# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--29_06:18:29-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **355,480 measurements** from **39** stations.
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
| 2026-12-29 06:18:29 | Thalgahagoda (Nilwala Ganga) | 0.54 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-29 06:17:15 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:16:57 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.30 | 🟢 Normal | -0.016 |  |
| 2026-12-29 06:14:34 | Ellagawa (Kalu Ganga) | 5.16 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-29 06:13:37 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:12:18 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | -0.009 |  |
| 2026-12-29 06:11:36 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | -0.018 |  |
| 2026-12-29 06:10:00 | Moragaswewa (Deduru Oya) | 0.62 | 🟢 Normal | -0.009 |  |
| 2026-12-29 06:09:54 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:09:21 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-29 06:08:51 | Peradeniya (Mahaweli Ganga) | 1.82 | 🟢 Normal | -0.072 |  |
| 2026-12-29 06:08:01 | Rathnapura (Kalu Ganga) | 1.69 | 🟢 Normal | 144.000 | 🔺 Rising |
| 2026-12-29 06:08:00 | Rathnapura (Kalu Ganga) | 1.65 | 🟢 Normal | 144.000 | 🔺 Rising |
| 2026-12-29 06:07:52 | Hanwella (Kelani Ganga) | 0.90 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-29 06:07:45 | Urawa (Nilwala Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:06:58 | Putupaula (Kalu Ganga) | 0.96 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-29 06:05:58 | Glencourse (Kelani Ganga) | 9.18 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:05:41 | Weraganthota (Mahaweli Ganga) | -1.13 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-29 06:05:16 | Dunamale (Aththanagalu Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:05:11 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:04:13 | Holombuwa (Kelani Ganga) | 0.36 | 🟢 Normal | -0.052 |  |
| 2026-12-29 06:04:08 | Glencourse (Kelani Ganga) | 9.18 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:03:20 | Giriulla (Maha Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:03:12 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | -0.107 |  |
| 2026-12-29 06:03:00 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:02:50 | Deraniyagala (Kelani Ganga) | 0.47 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:02:26 | Panadugama (Nilwala Ganga) | 3.23 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-29 06:02:18 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:02:12 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:01:42 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:01:41 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:01:26 | Manampitiya (Mahaweli Ganga) | 1.93 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-29 06:01:09 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:01:06 | Thawalama (Gin Ganga) | 1.62 | 🟢 Normal | -0.022 |  |
| 2026-12-29 06:01:02 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:00:43 | Baddegama (Gin Ganga) | 1.38 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-29 06:00:37 | Magura (Kalu Ganga) | 2.08 | 🟢 Normal | -0.034 |  |
| 2026-12-29 06:00:21 | Siyambalanduwa (Heda Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:00:17 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 06:08:01 | Rathnapura (Kalu Ganga) | 1.69 | 🟢 Normal | 144.000 | 🔺 Rising |
| 2026-12-29 06:01:26 | Manampitiya (Mahaweli Ganga) | 1.93 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-29 06:07:52 | Hanwella (Kelani Ganga) | 0.90 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-29 06:06:58 | Putupaula (Kalu Ganga) | 0.96 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-29 06:02:26 | Panadugama (Nilwala Ganga) | 3.23 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-29 06:09:21 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-29 06:00:43 | Baddegama (Gin Ganga) | 1.38 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-29 06:14:34 | Ellagawa (Kalu Ganga) | 5.16 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-29 06:18:29 | Thalgahagoda (Nilwala Ganga) | 0.54 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-29 06:05:41 | Weraganthota (Mahaweli Ganga) | -1.13 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-29 06:01:41 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:00:17 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:01:42 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:01:02 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 05:12:34 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:03:20 | Giriulla (Maha Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:13:37 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:17:15 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:02:50 | Deraniyagala (Kelani Ganga) | 0.47 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:05:58 | Glencourse (Kelani Ganga) | 9.18 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:02:12 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:00:21 | Siyambalanduwa (Heda Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:05:16 | Dunamale (Aththanagalu Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:05:11 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:03:00 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-28 17:01:00 | Thanthirimale (Malwathu Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:07:45 | Urawa (Nilwala Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:01:09 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:09:54 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:10:00 | Moragaswewa (Deduru Oya) | 0.62 | 🟢 Normal | -0.009 |  |
| 2026-12-29 06:12:18 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | -0.009 |  |
| 2026-12-28 18:05:56 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.010 |  |
| 2026-12-29 06:16:57 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.30 | 🟢 Normal | -0.016 |  |
| 2026-12-29 06:11:36 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | -0.018 |  |
| 2026-12-29 06:01:06 | Thawalama (Gin Ganga) | 1.62 | 🟢 Normal | -0.022 |  |
| 2026-12-29 06:00:37 | Magura (Kalu Ganga) | 2.08 | 🟢 Normal | -0.034 |  |
| 2026-12-29 06:04:13 | Holombuwa (Kelani Ganga) | 0.36 | 🟢 Normal | -0.052 |  |
| 2026-12-29 06:08:51 | Peradeniya (Mahaweli Ganga) | 1.82 | 🟢 Normal | -0.072 |  |
| 2026-12-29 06:03:12 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | -0.107 |  |

## River Water Level Charts by Station

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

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

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)