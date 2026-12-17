# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--18_04:27:06-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **345,562 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 04:27:06 | Rathnapura (Kalu Ganga) | 1.40 | 🟢 Normal | -0.012 |  |
| 2026-12-18 04:17:43 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:13:19 | Baddegama (Gin Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:12:54 | Dunamale (Aththanagalu Oya) | 1.33 | 🟢 Normal | -0.094 |  |
| 2026-12-18 04:08:56 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-18 04:08:29 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-18 04:07:02 | Badalgama (Maha Oya) | 2.72 | 🟢 Normal | -0.009 |  |
| 2026-12-18 04:06:17 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:06:03 | Hanwella (Kelani Ganga) | 1.61 | 🟢 Normal | -0.019 |  |
| 2026-12-18 04:05:33 | Putupaula (Kalu Ganga) | 0.72 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-18 04:05:20 | Glencourse (Kelani Ganga) | 9.85 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-18 04:05:04 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:04:31 | Manampitiya (Mahaweli Ganga) | 2.28 | 🟢 Normal | -0.285 |  |
| 2026-12-18 04:04:30 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:04:09 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:03:51 | Siyambalanduwa (Heda Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:03:38 | Padiyathalawa (Maduru Oya) | 0.95 | 🟢 Normal | -0.010 |  |
| 2026-12-18 04:03:20 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 04:03:03 | Nakkala (Kumbukkan Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:02:50 | Giriulla (Maha Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:02:46 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:02:45 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:02:27 | Norwood (Kelani Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:02:27 | Moragaswewa (Deduru Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-18 04:02:14 | Peradeniya (Mahaweli Ganga) | 2.70 | 🟢 Normal | -0.042 |  |
| 2026-12-18 04:02:11 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:02:04 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:01:49 | Wellawaya (Kirindi Oya) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-18 04:01:39 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:01:38 | Horowpothana (Yan Oya) | 2.23 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-18 04:01:20 | Ellagawa (Kalu Ganga) | 5.07 | 🟢 Normal | -0.010 |  |
| 2026-12-18 04:01:18 | Holombuwa (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:00:35 | Magura (Kalu Ganga) | 1.42 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 18:02:48 | Weraganthota (Mahaweli Ganga) | 0.14 | 🟢 Normal | 1.382 | 🔺 Rising |
| 2026-12-18 04:08:56 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-18 04:08:29 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-18 04:05:20 | Glencourse (Kelani Ganga) | 9.85 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-18 04:05:33 | Putupaula (Kalu Ganga) | 0.72 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-18 04:01:38 | Horowpothana (Yan Oya) | 2.23 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-18 04:03:20 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 04:02:11 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:03:03 | Nakkala (Kumbukkan Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:04:09 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:17:43 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:02:50 | Giriulla (Maha Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:00:35 | Magura (Kalu Ganga) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:06:17 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:02:27 | Norwood (Kelani Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:02:04 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:13:19 | Baddegama (Gin Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:03:51 | Siyambalanduwa (Heda Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:01:39 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:01:18 | Holombuwa (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:01:30 | Thanthirimale (Malwathu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:05:04 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:04:30 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:02:46 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 03:03:45 | Thanamalwila (Kirindi Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-18 04:07:02 | Badalgama (Maha Oya) | 2.72 | 🟢 Normal | -0.009 |  |
| 2026-12-18 04:01:49 | Wellawaya (Kirindi Oya) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-18 04:02:27 | Moragaswewa (Deduru Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-18 04:01:20 | Ellagawa (Kalu Ganga) | 5.07 | 🟢 Normal | -0.010 |  |
| 2026-12-18 04:03:38 | Padiyathalawa (Maduru Oya) | 0.95 | 🟢 Normal | -0.010 |  |
| 2026-12-18 04:27:06 | Rathnapura (Kalu Ganga) | 1.40 | 🟢 Normal | -0.012 |  |
| 2026-12-18 03:09:01 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.13 | 🟢 Normal | -0.016 |  |
| 2026-12-18 04:06:03 | Hanwella (Kelani Ganga) | 1.61 | 🟢 Normal | -0.019 |  |
| 2026-12-17 18:02:45 | Galgamuwa (Mee Oya) | 0.95 | 🟢 Normal | -0.020 |  |
| 2026-12-18 03:20:29 | Moraketiya (Walawe Ganga) | 1.30 | 🟢 Normal | -0.038 |  |
| 2026-12-18 04:02:14 | Peradeniya (Mahaweli Ganga) | 2.70 | 🟢 Normal | -0.042 |  |
| 2026-12-18 04:12:54 | Dunamale (Aththanagalu Oya) | 1.33 | 🟢 Normal | -0.094 |  |
| 2026-12-18 04:04:31 | Manampitiya (Mahaweli Ganga) | 2.28 | 🟢 Normal | -0.285 |  |
| 2026-12-18 03:03:53 | Panadugama (Nilwala Ganga) | 3.15 | 🟢 Normal | -5.143 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)