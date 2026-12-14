# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--14_16:05:17-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,431 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **27** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 16:05:17 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 16:04:59 | Giriulla (Maha Oya) | 2.03 | 🟢 Normal | -0.009 |  |
| 2026-12-14 16:04:57 | Holombuwa (Kelani Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-14 16:04:56 | Katharagama (Menik Ganga) | -0.06 | 🟢 Normal | -0.010 |  |
| 2026-12-14 16:04:56 | Ellagawa (Kalu Ganga) | 5.32 | 🟢 Normal | -0.050 |  |
| 2026-12-14 16:04:48 | Thanthirimale (Malwathu Oya) | 2.51 | 🟢 Normal | -0.010 |  |
| 2026-12-14 16:04:43 | Glencourse (Kelani Ganga) | 9.93 | 🟢 Normal | -0.029 |  |
| 2026-12-14 16:04:25 | Galgamuwa (Mee Oya) | 1.10 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 16:04:06 | Putupaula (Kalu Ganga) | 0.76 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-14 16:03:47 | Wellawaya (Kirindi Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-14 16:03:43 | Kithulgala (Kelani Ganga) | 1.48 | 🟢 Normal | -0.266 |  |
| 2026-12-14 16:03:25 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.90 | 🟢 Normal | -0.021 |  |
| 2026-12-14 16:03:13 | Badalgama (Maha Oya) | 3.28 | 🟢 Normal | -0.020 |  |
| 2026-12-14 16:02:56 | Nakkala (Kumbukkan Oya) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-12-14 16:02:42 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-14 16:02:39 | Hanwella (Kelani Ganga) | 1.82 | 🟢 Normal | -0.030 |  |
| 2026-12-14 16:02:36 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 16:02:16 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | -0.050 |  |
| 2026-12-14 16:02:13 | Manampitiya (Mahaweli Ganga) | 3.45 | 🟡 Alert | -0.034 |  |
| 2026-12-14 16:02:13 | Thanamalwila (Kirindi Oya) | 0.96 | 🟢 Normal | -0.010 |  |
| 2026-12-14 16:02:07 | Weraganthota (Mahaweli Ganga) | -0.80 | 🟢 Normal | -0.224 |  |
| 2026-12-14 16:02:04 | Padiyathalawa (Maduru Oya) | 1.30 | 🟢 Normal | -0.055 |  |
| 2026-12-14 16:01:56 | Moragaswewa (Deduru Oya) | 4.04 | 🟢 Normal | -0.020 |  |
| 2026-12-14 16:01:28 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-14 16:01:05 | Kuda Oya (Kirindi Oya) | 1.49 | 🟢 Normal | -0.011 |  |
| 2026-12-14 16:00:49 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:25:32 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | -0.008 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 16:02:13 | Manampitiya (Mahaweli Ganga) | 3.45 | 🟡 Alert | -0.034 |  |
| 2026-12-14 16:01:28 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-14 16:04:06 | Putupaula (Kalu Ganga) | 0.76 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-14 15:07:03 | Horowpothana (Yan Oya) | 2.40 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-14 16:04:25 | Galgamuwa (Mee Oya) | 1.10 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 16:02:36 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 16:03:47 | Wellawaya (Kirindi Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-14 16:00:49 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-14 16:05:17 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:05:38 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:20:44 | Panadugama (Nilwala Ganga) | 3.40 | 🟢 Normal | 0.000 |  |
| 2026-12-14 16:02:42 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:07:13 | Dunamale (Aththanagalu Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-14 16:04:57 | Holombuwa (Kelani Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:17:21 | Thalgahagoda (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:25:32 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | -0.008 |  |
| 2026-12-14 15:11:39 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | -0.009 |  |
| 2026-12-14 16:04:59 | Giriulla (Maha Oya) | 2.03 | 🟢 Normal | -0.009 |  |
| 2026-12-14 16:04:48 | Thanthirimale (Malwathu Oya) | 2.51 | 🟢 Normal | -0.010 |  |
| 2026-12-14 16:02:13 | Thanamalwila (Kirindi Oya) | 0.96 | 🟢 Normal | -0.010 |  |
| 2026-12-14 16:04:56 | Katharagama (Menik Ganga) | -0.06 | 🟢 Normal | -0.010 |  |
| 2026-12-14 15:00:49 | Siyambalanduwa (Heda Oya) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-14 16:02:56 | Nakkala (Kumbukkan Oya) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-12-14 15:03:56 | Peradeniya (Mahaweli Ganga) | 3.35 | 🟢 Normal | -0.010 |  |
| 2026-12-14 16:01:05 | Kuda Oya (Kirindi Oya) | 1.49 | 🟢 Normal | -0.011 |  |
| 2026-12-14 15:02:32 | Thawalama (Gin Ganga) | 1.58 | 🟢 Normal | -0.013 |  |
| 2026-12-14 16:03:13 | Badalgama (Maha Oya) | 3.28 | 🟢 Normal | -0.020 |  |
| 2026-12-14 16:01:56 | Moragaswewa (Deduru Oya) | 4.04 | 🟢 Normal | -0.020 |  |
| 2026-12-14 15:05:22 | Baddegama (Gin Ganga) | 1.20 | 🟢 Normal | -0.020 |  |
| 2026-12-14 16:03:25 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.90 | 🟢 Normal | -0.021 |  |
| 2026-12-14 15:06:46 | Rathnapura (Kalu Ganga) | 1.65 | 🟢 Normal | -0.021 |  |
| 2026-12-14 16:04:43 | Glencourse (Kelani Ganga) | 9.93 | 🟢 Normal | -0.029 |  |
| 2026-12-14 16:02:39 | Hanwella (Kelani Ganga) | 1.82 | 🟢 Normal | -0.030 |  |
| 2026-12-14 15:05:44 | Magura (Kalu Ganga) | 1.64 | 🟢 Normal | -0.039 |  |
| 2026-12-14 16:04:56 | Ellagawa (Kalu Ganga) | 5.32 | 🟢 Normal | -0.050 |  |
| 2026-12-14 16:02:16 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | -0.050 |  |
| 2026-12-14 16:02:04 | Padiyathalawa (Maduru Oya) | 1.30 | 🟢 Normal | -0.055 |  |
| 2026-12-14 16:02:07 | Weraganthota (Mahaweli Ganga) | -0.80 | 🟢 Normal | -0.224 |  |
| 2026-12-14 16:03:43 | Kithulgala (Kelani Ganga) | 1.48 | 🟢 Normal | -0.266 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)