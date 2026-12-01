# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--01_18:06:37-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **330,871 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 18:06:37 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:05:38 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | -0.068 |  |
| 2026-12-01 18:05:34 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:05:30 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-01 18:05:25 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:05:11 | Badalgama (Maha Oya) | 2.67 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:04:37 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:04:34 | Glencourse (Kelani Ganga) | 9.63 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:04:29 | Holombuwa (Kelani Ganga) | 0.69 | 🟢 Normal | -0.010 |  |
| 2026-12-01 18:04:26 | Siyambalanduwa (Heda Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:03:52 | Thawalama (Gin Ganga) | 1.85 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-01 18:03:21 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | -0.021 |  |
| 2026-12-01 18:03:18 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | -0.023 |  |
| 2026-12-01 18:03:17 | Pitabeddara (Nilwala Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:03:05 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:02:57 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.34 | 🟢 Normal | -0.040 |  |
| 2026-12-01 18:02:56 | Thalgahagoda (Nilwala Ganga) | 1.21 | 🟢 Normal | -0.021 |  |
| 2026-12-01 18:02:43 | Ellagawa (Kalu Ganga) | 5.14 | 🟢 Normal | -0.040 |  |
| 2026-12-01 18:02:38 | Giriulla (Maha Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:02:38 | Wellawaya (Kirindi Oya) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-01 18:02:36 | Magura (Kalu Ganga) | 1.95 | 🟢 Normal | -0.012 |  |
| 2026-12-01 18:02:24 | Manampitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:02:18 | Galgamuwa (Mee Oya) | 0.14 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:02:15 | Moragaswewa (Deduru Oya) | 0.54 | 🟢 Normal | -0.011 |  |
| 2026-12-01 18:02:07 | Horowpothana (Yan Oya) | 1.90 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 18:02:01 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-01 18:01:55 | Rathnapura (Kalu Ganga) | 1.61 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-01 18:01:48 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:01:40 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-01 18:01:26 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:00:54 | Glencourse (Kelani Ganga) | 9.63 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:00:50 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | -0.012 |  |
| 2026-12-01 18:00:50 | Baddegama (Gin Ganga) | 1.59 | 🟢 Normal | -0.065 |  |
| 2026-12-01 18:00:49 | Nakkala (Kumbukkan Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:00:48 | Nakkala (Kumbukkan Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:00:47 | Thanthirimale (Malwathu Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:00:14 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-01 18:00:05 | Dunamale (Aththanagalu Oya) | 1.89 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 18:00:14 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-01 18:03:52 | Thawalama (Gin Ganga) | 1.85 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-01 18:02:01 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-01 18:01:55 | Rathnapura (Kalu Ganga) | 1.61 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-01 18:01:40 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-01 18:02:07 | Horowpothana (Yan Oya) | 1.90 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 18:03:05 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:00:49 | Nakkala (Kumbukkan Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:02:38 | Giriulla (Maha Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:02:18 | Galgamuwa (Mee Oya) | 0.14 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:03:17 | Pitabeddara (Nilwala Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:01:48 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:04:37 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:05:34 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:04:34 | Glencourse (Kelani Ganga) | 9.63 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:06:37 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:04:26 | Siyambalanduwa (Heda Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:00:05 | Dunamale (Aththanagalu Oya) | 1.89 | 🟢 Normal | 0.000 |  |
| 2026-12-01 17:05:50 | Thaldena (Mahaweli Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:05:25 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:05:11 | Badalgama (Maha Oya) | 2.67 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:02:24 | Manampitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:00:47 | Thanthirimale (Malwathu Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:01:26 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-01 17:14:15 | Urawa (Nilwala Ganga) | 0.94 | 🟢 Normal | -0.009 |  |
| 2026-12-01 18:02:38 | Wellawaya (Kirindi Oya) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-01 18:05:30 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-01 18:04:29 | Holombuwa (Kelani Ganga) | 0.69 | 🟢 Normal | -0.010 |  |
| 2026-12-01 18:02:15 | Moragaswewa (Deduru Oya) | 0.54 | 🟢 Normal | -0.011 |  |
| 2026-12-01 18:00:50 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | -0.012 |  |
| 2026-12-01 18:02:36 | Magura (Kalu Ganga) | 1.95 | 🟢 Normal | -0.012 |  |
| 2026-12-01 18:02:56 | Thalgahagoda (Nilwala Ganga) | 1.21 | 🟢 Normal | -0.021 |  |
| 2026-12-01 18:03:21 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | -0.021 |  |
| 2026-12-01 18:03:18 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | -0.023 |  |
| 2026-12-01 16:38:17 | Panadugama (Nilwala Ganga) | 4.51 | 🟢 Normal | -0.026 |  |
| 2026-12-01 18:02:57 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.34 | 🟢 Normal | -0.040 |  |
| 2026-12-01 18:02:43 | Ellagawa (Kalu Ganga) | 5.14 | 🟢 Normal | -0.040 |  |
| 2026-12-01 18:00:50 | Baddegama (Gin Ganga) | 1.59 | 🟢 Normal | -0.065 |  |
| 2026-12-01 18:05:38 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | -0.068 |  |

## River Water Level Charts by Station

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)