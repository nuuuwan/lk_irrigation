# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--01_13:28:00-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **330,676 measurements** from **39** stations.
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
| 2026-12-01 13:28:00 | Thanthirimale (Malwathu Oya) | 1.09 | 🟢 Normal | -0.007 |  |
| 2026-12-01 13:16:47 | Baddegama (Gin Ganga) | 1.87 | 🟢 Normal | -0.014 |  |
| 2026-12-01 13:15:21 | Thalgahagoda (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:10:58 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | -0.026 |  |
| 2026-12-01 13:10:16 | Putupaula (Kalu Ganga) | 0.76 | 🟢 Normal | -0.046 |  |
| 2026-12-01 13:10:05 | Urawa (Nilwala Ganga) | 0.96 | 🟢 Normal | -0.005 |  |
| 2026-12-01 13:08:54 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | -0.026 |  |
| 2026-12-01 13:08:43 | Holombuwa (Kelani Ganga) | 0.72 | 🟢 Normal | -0.010 |  |
| 2026-12-01 13:08:38 | Magura (Kalu Ganga) | 2.10 | 🟢 Normal | -0.082 |  |
| 2026-12-01 13:08:00 | Badalgama (Maha Oya) | 2.68 | 🟢 Normal | -0.011 |  |
| 2026-12-01 13:07:27 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:06:39 | Glencourse (Kelani Ganga) | 9.91 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:06:06 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | -0.111 |  |
| 2026-12-01 13:06:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.52 | 🟢 Normal | -0.038 |  |
| 2026-12-01 13:05:49 | Thaldena (Mahaweli Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:05:39 | Moragaswewa (Deduru Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:05:17 | Moraketiya (Walawe Ganga) | 1.19 | 🟢 Normal | -0.039 |  |
| 2026-12-01 13:04:54 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:04:28 | Ellagawa (Kalu Ganga) | 5.28 | 🟢 Normal | -0.019 |  |
| 2026-12-01 13:04:11 | Pitabeddara (Nilwala Ganga) | 1.37 | 🟢 Normal | -0.019 |  |
| 2026-12-01 13:04:06 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:04:04 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | -0.020 |  |
| 2026-12-01 13:03:38 | Panadugama (Nilwala Ganga) | 4.60 | 🟢 Normal | -0.020 |  |
| 2026-12-01 13:03:38 | Thawalama (Gin Ganga) | 1.79 | 🟢 Normal | -0.019 |  |
| 2026-12-01 13:03:22 | Rathnapura (Kalu Ganga) | 1.59 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-01 13:03:13 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:03:06 | Hanwella (Kelani Ganga) | 1.67 | 🟢 Normal | -0.010 |  |
| 2026-12-01 13:02:59 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:02:58 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:02:33 | Galgamuwa (Mee Oya) | 0.15 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:02:10 | Kithulgala (Kelani Ganga) | 1.50 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-01 13:02:08 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:02:06 | Manampitiya (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-01 13:02:06 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:01:59 | Moragaswewa (Deduru Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:01:07 | Horowpothana (Yan Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:00:32 | Nakkala (Kumbukkan Oya) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:00:25 | Siyambalanduwa (Heda Oya) | 0.59 | 🟢 Normal | 0.010 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 13:02:06 | Manampitiya (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-01 13:02:10 | Kithulgala (Kelani Ganga) | 1.50 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-01 13:03:22 | Rathnapura (Kalu Ganga) | 1.59 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-01 13:00:25 | Siyambalanduwa (Heda Oya) | 0.59 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 13:02:59 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:00:32 | Nakkala (Kumbukkan Oya) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:05:39 | Moragaswewa (Deduru Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:04:54 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:07:27 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:02:08 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:01:07 | Horowpothana (Yan Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:02:33 | Galgamuwa (Mee Oya) | 0.15 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:02:06 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:02:58 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:06:39 | Glencourse (Kelani Ganga) | 9.91 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:05:49 | Thaldena (Mahaweli Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:04:06 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:15:21 | Thalgahagoda (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:00:36 | Kuda Oya (Kirindi Oya) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:03:13 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:10:05 | Urawa (Nilwala Ganga) | 0.96 | 🟢 Normal | -0.005 |  |
| 2026-12-01 13:28:00 | Thanthirimale (Malwathu Oya) | 1.09 | 🟢 Normal | -0.007 |  |
| 2026-12-01 12:07:18 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | -0.009 |  |
| 2026-12-01 13:08:43 | Holombuwa (Kelani Ganga) | 0.72 | 🟢 Normal | -0.010 |  |
| 2026-12-01 13:03:06 | Hanwella (Kelani Ganga) | 1.67 | 🟢 Normal | -0.010 |  |
| 2026-12-01 13:08:00 | Badalgama (Maha Oya) | 2.68 | 🟢 Normal | -0.011 |  |
| 2026-12-01 13:16:47 | Baddegama (Gin Ganga) | 1.87 | 🟢 Normal | -0.014 |  |
| 2026-12-01 13:04:11 | Pitabeddara (Nilwala Ganga) | 1.37 | 🟢 Normal | -0.019 |  |
| 2026-12-01 13:04:28 | Ellagawa (Kalu Ganga) | 5.28 | 🟢 Normal | -0.019 |  |
| 2026-12-01 13:03:38 | Thawalama (Gin Ganga) | 1.79 | 🟢 Normal | -0.019 |  |
| 2026-12-01 13:04:04 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | -0.020 |  |
| 2026-12-01 13:03:38 | Panadugama (Nilwala Ganga) | 4.60 | 🟢 Normal | -0.020 |  |
| 2026-12-01 13:10:58 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | -0.026 |  |
| 2026-12-01 13:08:54 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | -0.026 |  |
| 2026-12-01 13:06:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.52 | 🟢 Normal | -0.038 |  |
| 2026-12-01 13:05:17 | Moraketiya (Walawe Ganga) | 1.19 | 🟢 Normal | -0.039 |  |
| 2026-12-01 13:10:16 | Putupaula (Kalu Ganga) | 0.76 | 🟢 Normal | -0.046 |  |
| 2026-12-01 13:08:38 | Magura (Kalu Ganga) | 2.10 | 🟢 Normal | -0.082 |  |
| 2026-12-01 13:06:06 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | -0.111 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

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

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)