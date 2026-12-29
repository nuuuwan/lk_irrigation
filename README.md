# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--29_07:11:14-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **355,512 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **32** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 07:11:14 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-29 07:10:18 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-29 07:09:50 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 07:09:18 | Magura (Kalu Ganga) | 2.04 | 🟢 Normal | -0.035 |  |
| 2026-12-29 07:08:38 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.093 |  |
| 2026-12-29 07:07:11 | Peradeniya (Mahaweli Ganga) | 1.79 | 🟢 Normal | -0.031 |  |
| 2026-12-29 07:06:57 | Panadugama (Nilwala Ganga) | 3.25 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-29 07:06:49 | Thanthirimale (Malwathu Oya) | 1.48 | 🟢 Normal | 0.002 |  |
| 2026-12-29 07:05:44 | Holombuwa (Kelani Ganga) | 0.34 | 🟢 Normal | -0.020 |  |
| 2026-12-29 07:04:31 | Putupaula (Kalu Ganga) | 0.90 | 🟢 Normal | -0.063 |  |
| 2026-12-29 07:04:20 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-29 07:04:10 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 07:03:49 | Dunamale (Aththanagalu Oya) | 0.85 | 🟢 Normal | -0.010 |  |
| 2026-12-29 07:03:45 | Glencourse (Kelani Ganga) | 9.16 | 🟢 Normal | -0.021 |  |
| 2026-12-29 07:03:41 | Siyambalanduwa (Heda Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-29 07:03:33 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-29 07:03:29 | Ellagawa (Kalu Ganga) | 5.17 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-29 07:03:25 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 07:03:05 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-29 07:02:55 | Hanwella (Kelani Ganga) | 0.95 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-29 07:02:48 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 07:02:30 | Kithulgala (Kelani Ganga) | 1.72 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-29 07:02:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.17 | 🟢 Normal | -0.172 |  |
| 2026-12-29 07:02:19 | Rathnapura (Kalu Ganga) | 1.68 | 🟢 Normal | -0.011 |  |
| 2026-12-29 07:02:13 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.040 |  |
| 2026-12-29 07:01:56 | Moragaswewa (Deduru Oya) | 0.61 | 🟢 Normal | -0.012 |  |
| 2026-12-29 07:01:42 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-29 07:01:36 | Weraganthota (Mahaweli Ganga) | -1.19 | 🟢 Normal | -0.064 |  |
| 2026-12-29 07:01:18 | Manampitiya (Mahaweli Ganga) | 1.97 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-29 07:01:15 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-29 07:00:07 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:33:26 | Galgamuwa (Mee Oya) | 1.55 | 🟢 Normal | 0.108 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 06:33:26 | Galgamuwa (Mee Oya) | 1.55 | 🟢 Normal | 0.108 | 🔺 Rising |
| 2026-12-29 07:02:30 | Kithulgala (Kelani Ganga) | 1.72 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-29 07:02:55 | Hanwella (Kelani Ganga) | 0.95 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-29 07:01:18 | Manampitiya (Mahaweli Ganga) | 1.97 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-29 06:00:43 | Baddegama (Gin Ganga) | 1.38 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-29 07:06:57 | Panadugama (Nilwala Ganga) | 3.25 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-29 06:18:29 | Thalgahagoda (Nilwala Ganga) | 0.54 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-29 07:03:29 | Ellagawa (Kalu Ganga) | 5.17 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-29 07:04:20 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-29 07:09:50 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 07:06:49 | Thanthirimale (Malwathu Oya) | 1.48 | 🟢 Normal | 0.002 |  |
| 2026-12-29 07:03:33 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-29 07:10:18 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-29 05:12:34 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:03:20 | Giriulla (Maha Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:17:15 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-29 07:01:15 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-29 07:02:48 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 07:03:41 | Siyambalanduwa (Heda Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-29 07:03:25 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 07:04:10 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 06:07:45 | Urawa (Nilwala Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-29 07:11:14 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-29 07:01:42 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-29 07:03:05 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-29 07:03:49 | Dunamale (Aththanagalu Oya) | 0.85 | 🟢 Normal | -0.010 |  |
| 2026-12-29 07:02:19 | Rathnapura (Kalu Ganga) | 1.68 | 🟢 Normal | -0.011 |  |
| 2026-12-29 07:01:56 | Moragaswewa (Deduru Oya) | 0.61 | 🟢 Normal | -0.012 |  |
| 2026-12-29 07:05:44 | Holombuwa (Kelani Ganga) | 0.34 | 🟢 Normal | -0.020 |  |
| 2026-12-29 07:03:45 | Glencourse (Kelani Ganga) | 9.16 | 🟢 Normal | -0.021 |  |
| 2026-12-29 06:01:06 | Thawalama (Gin Ganga) | 1.62 | 🟢 Normal | -0.022 |  |
| 2026-12-29 07:07:11 | Peradeniya (Mahaweli Ganga) | 1.79 | 🟢 Normal | -0.031 |  |
| 2026-12-29 07:09:18 | Magura (Kalu Ganga) | 2.04 | 🟢 Normal | -0.035 |  |
| 2026-12-29 07:02:13 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.040 |  |
| 2026-12-29 07:04:31 | Putupaula (Kalu Ganga) | 0.90 | 🟢 Normal | -0.063 |  |
| 2026-12-29 07:01:36 | Weraganthota (Mahaweli Ganga) | -1.19 | 🟢 Normal | -0.064 |  |
| 2026-12-29 07:08:38 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.093 |  |
| 2026-12-29 06:03:12 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | -0.107 |  |
| 2026-12-29 07:02:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.17 | 🟢 Normal | -0.172 |  |

## River Water Level Charts by Station

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)