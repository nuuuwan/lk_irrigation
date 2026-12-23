# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--23_20:30:47-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **350,657 measurements** from **39** stations.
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
| 2026-12-23 20:30:47 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:24:23 | Moragaswewa (Deduru Oya) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:18:02 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | -0.010 |  |
| 2026-12-23 20:17:39 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:11:59 | Magura (Kalu Ganga) | 1.83 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-23 20:11:09 | Panadugama (Nilwala Ganga) | 3.65 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-23 20:10:01 | Thalgahagoda (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:09:59 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:09:04 | Padiyathalawa (Maduru Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:08:49 | Urawa (Nilwala Ganga) | 0.94 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-23 20:08:03 | Rathnapura (Kalu Ganga) | 1.23 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-23 20:08:01 | Baddegama (Gin Ganga) | 1.54 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-23 20:06:25 | Badalgama (Maha Oya) | 2.37 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:06:17 | Peradeniya (Mahaweli Ganga) | 1.91 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-23 20:06:14 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:05:32 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:05:15 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:04:58 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.19 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-23 20:03:59 | Thawalama (Gin Ganga) | 1.72 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-23 20:03:54 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:03:50 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.039 |  |
| 2026-12-23 20:03:43 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:03:32 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-23 20:03:27 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | -0.040 |  |
| 2026-12-23 20:02:56 | Ellagawa (Kalu Ganga) | 4.45 | 🟢 Normal | -0.010 |  |
| 2026-12-23 20:02:54 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-23 20:02:40 | Dunamale (Aththanagalu Oya) | 1.12 | 🟢 Normal | -0.060 |  |
| 2026-12-23 20:02:27 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:02:07 | Siyambalanduwa (Heda Oya) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:02:06 | Moragaswewa (Deduru Oya) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:02:00 | Kithulgala (Kelani Ganga) | 1.61 | 🟢 Normal | -0.221 |  |
| 2026-12-23 20:01:55 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.032 |  |
| 2026-12-23 20:01:42 | Pitabeddara (Nilwala Ganga) | 1.40 | 🟢 Normal | 0.115 | 🔺 Rising |
| 2026-12-23 20:01:41 | Manampitiya (Mahaweli Ganga) | 1.39 | 🟢 Normal | -0.010 |  |
| 2026-12-23 20:01:15 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 20:01:10 | Nakkala (Kumbukkan Oya) | 1.04 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 20:01:42 | Pitabeddara (Nilwala Ganga) | 1.40 | 🟢 Normal | 0.115 | 🔺 Rising |
| 2026-12-23 20:11:59 | Magura (Kalu Ganga) | 1.83 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-23 20:08:01 | Baddegama (Gin Ganga) | 1.54 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-23 20:03:59 | Thawalama (Gin Ganga) | 1.72 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-23 20:02:54 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-23 20:11:09 | Panadugama (Nilwala Ganga) | 3.65 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-23 20:08:03 | Rathnapura (Kalu Ganga) | 1.23 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-23 20:08:49 | Urawa (Nilwala Ganga) | 0.94 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-23 20:06:17 | Peradeniya (Mahaweli Ganga) | 1.91 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-23 20:04:58 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.19 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-23 20:01:15 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 18:04:10 | Weraganthota (Mahaweli Ganga) | -1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:01:10 | Nakkala (Kumbukkan Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:24:23 | Moragaswewa (Deduru Oya) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:03:54 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:17:39 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:30:47 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:03:13 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:03:43 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:09:04 | Padiyathalawa (Maduru Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:09:59 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:05:15 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:02:07 | Siyambalanduwa (Heda Oya) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:10:02 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-23 19:06:05 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:06:25 | Badalgama (Maha Oya) | 2.37 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:06:14 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:10:01 | Thalgahagoda (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:05:32 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-23 20:18:02 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | -0.010 |  |
| 2026-12-23 20:03:32 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-23 20:01:41 | Manampitiya (Mahaweli Ganga) | 1.39 | 🟢 Normal | -0.010 |  |
| 2026-12-23 20:02:56 | Ellagawa (Kalu Ganga) | 4.45 | 🟢 Normal | -0.010 |  |
| 2026-12-23 18:03:18 | Thanthirimale (Malwathu Oya) | 1.30 | 🟢 Normal | -0.020 |  |
| 2026-12-23 20:01:55 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.032 |  |
| 2026-12-23 20:03:50 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.039 |  |
| 2026-12-23 20:03:27 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | -0.040 |  |
| 2026-12-23 20:02:40 | Dunamale (Aththanagalu Oya) | 1.12 | 🟢 Normal | -0.060 |  |
| 2026-12-23 20:02:00 | Kithulgala (Kelani Ganga) | 1.61 | 🟢 Normal | -0.221 |  |

## River Water Level Charts by Station

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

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

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)