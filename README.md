# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--01_10:23:03-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **330,562 measurements** from **39** stations.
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
| 2026-12-01 10:23:03 | Magura (Kalu Ganga) | 2.40 | 🟢 Normal | -0.085 |  |
| 2026-12-01 10:17:25 | Thalgahagoda (Nilwala Ganga) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-01 10:15:21 | Panadugama (Nilwala Ganga) | 4.70 | 🟢 Normal | -0.035 |  |
| 2026-12-01 10:13:55 | Baddegama (Gin Ganga) | 1.93 | 🟢 Normal | -0.033 |  |
| 2026-12-01 10:07:44 | Urawa (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:07:39 | Manampitiya (Mahaweli Ganga) | 0.96 | 🟢 Normal | -0.009 |  |
| 2026-12-01 10:07:36 | Badalgama (Maha Oya) | 2.69 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:06:54 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:06:42 | Moraketiya (Walawe Ganga) | 1.43 | 🟢 Normal | -0.167 |  |
| 2026-12-01 10:06:03 | Glencourse (Kelani Ganga) | 9.95 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 10:05:44 | Moragaswewa (Deduru Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:05:38 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-01 10:05:25 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:04:57 | Peradeniya (Mahaweli Ganga) | 2.68 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-01 10:04:40 | Thawalama (Gin Ganga) | 1.83 | 🟢 Normal | -0.019 |  |
| 2026-12-01 10:04:27 | Galgamuwa (Mee Oya) | 0.15 | 🟢 Normal | -0.010 |  |
| 2026-12-01 10:04:24 | Dunamale (Aththanagalu Oya) | 2.06 | 🟢 Normal | -0.020 |  |
| 2026-12-01 10:04:23 | Ellagawa (Kalu Ganga) | 5.34 | 🟢 Normal | -0.022 |  |
| 2026-12-01 10:04:05 | Thanthirimale (Malwathu Oya) | 1.12 | 🟢 Normal | -0.009 |  |
| 2026-12-01 10:04:02 | Thaldena (Mahaweli Ganga) | 0.40 | 🟢 Normal | -0.020 |  |
| 2026-12-01 10:03:43 | Putupaula (Kalu Ganga) | 0.91 | 🟢 Normal | -0.040 |  |
| 2026-12-01 10:03:42 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:03:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.60 | 🟢 Normal | -0.013 |  |
| 2026-12-01 10:03:31 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:03:23 | Kuda Oya (Kirindi Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:03:11 | Hanwella (Kelani Ganga) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:03:09 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:03:03 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.010 |  |
| 2026-12-01 10:02:56 | Rathnapura (Kalu Ganga) | 1.63 | 🟢 Normal | -0.032 |  |
| 2026-12-01 10:02:52 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.092 |  |
| 2026-12-01 10:02:51 | Kithulgala (Kelani Ganga) | 1.49 | 🟢 Normal | -0.089 |  |
| 2026-12-01 10:02:32 | Deraniyagala (Kelani Ganga) | 0.67 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-01 10:02:31 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | -0.020 |  |
| 2026-12-01 10:02:30 | Siyambalanduwa (Heda Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:02:15 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:01:25 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:01:21 | Pitabeddara (Nilwala Ganga) | 1.41 | 🟢 Normal | -0.010 |  |
| 2026-12-01 10:01:19 | Horowpothana (Yan Oya) | 1.90 | 🟢 Normal | -0.010 |  |
| 2026-12-01 10:00:28 | Nakkala (Kumbukkan Oya) | 0.80 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 10:04:57 | Peradeniya (Mahaweli Ganga) | 2.68 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-01 10:02:32 | Deraniyagala (Kelani Ganga) | 0.67 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-01 10:05:38 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-01 10:06:03 | Glencourse (Kelani Ganga) | 9.95 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 10:03:31 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:05:44 | Moragaswewa (Deduru Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:03:09 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:02:15 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:03:42 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:01:25 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:03:11 | Hanwella (Kelani Ganga) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:06:54 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:02:30 | Siyambalanduwa (Heda Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:07:36 | Badalgama (Maha Oya) | 2.69 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:07:44 | Urawa (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:03:23 | Kuda Oya (Kirindi Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:05:25 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-01 10:07:39 | Manampitiya (Mahaweli Ganga) | 0.96 | 🟢 Normal | -0.009 |  |
| 2026-12-01 10:04:05 | Thanthirimale (Malwathu Oya) | 1.12 | 🟢 Normal | -0.009 |  |
| 2026-12-01 10:04:27 | Galgamuwa (Mee Oya) | 0.15 | 🟢 Normal | -0.010 |  |
| 2026-12-01 10:17:25 | Thalgahagoda (Nilwala Ganga) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-01 10:00:28 | Nakkala (Kumbukkan Oya) | 0.80 | 🟢 Normal | -0.010 |  |
| 2026-12-01 10:03:03 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.010 |  |
| 2026-12-01 10:01:19 | Horowpothana (Yan Oya) | 1.90 | 🟢 Normal | -0.010 |  |
| 2026-12-01 10:01:21 | Pitabeddara (Nilwala Ganga) | 1.41 | 🟢 Normal | -0.010 |  |
| 2026-12-01 10:03:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.60 | 🟢 Normal | -0.013 |  |
| 2026-12-01 10:04:40 | Thawalama (Gin Ganga) | 1.83 | 🟢 Normal | -0.019 |  |
| 2026-12-01 10:04:24 | Dunamale (Aththanagalu Oya) | 2.06 | 🟢 Normal | -0.020 |  |
| 2026-12-01 10:04:02 | Thaldena (Mahaweli Ganga) | 0.40 | 🟢 Normal | -0.020 |  |
| 2026-12-01 10:02:31 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | -0.020 |  |
| 2026-12-01 10:04:23 | Ellagawa (Kalu Ganga) | 5.34 | 🟢 Normal | -0.022 |  |
| 2026-12-01 10:02:56 | Rathnapura (Kalu Ganga) | 1.63 | 🟢 Normal | -0.032 |  |
| 2026-12-01 10:13:55 | Baddegama (Gin Ganga) | 1.93 | 🟢 Normal | -0.033 |  |
| 2026-12-01 10:15:21 | Panadugama (Nilwala Ganga) | 4.70 | 🟢 Normal | -0.035 |  |
| 2026-12-01 10:03:43 | Putupaula (Kalu Ganga) | 0.91 | 🟢 Normal | -0.040 |  |
| 2026-12-01 10:23:03 | Magura (Kalu Ganga) | 2.40 | 🟢 Normal | -0.085 |  |
| 2026-12-01 10:02:51 | Kithulgala (Kelani Ganga) | 1.49 | 🟢 Normal | -0.089 |  |
| 2026-12-01 10:02:52 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.092 |  |
| 2026-12-01 10:06:42 | Moraketiya (Walawe Ganga) | 1.43 | 🟢 Normal | -0.167 |  |

## River Water Level Charts by Station

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)