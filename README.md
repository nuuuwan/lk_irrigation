# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_04:30:46-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,895 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Magura — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 04:30:46 | Urawa (Nilwala Ganga) | 0.92 | 🟢 Normal | -0.007 |  |
| 2026-12-05 04:19:49 | Panadugama (Nilwala Ganga) | 5.13 | 🟡 Alert | -0.038 |  |
| 2026-12-05 04:18:05 | Peradeniya (Mahaweli Ganga) | 2.45 | 🟢 Normal | -0.076 |  |
| 2026-12-05 04:14:51 | Thaldena (Mahaweli Ganga) | 0.94 | 🟢 Normal | -0.025 |  |
| 2026-12-05 04:11:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.12 | 🟢 Normal | -5.873 |  |
| 2026-12-05 04:08:12 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.130 | 🔺 Rising |
| 2026-12-05 04:08:00 | Holombuwa (Kelani Ganga) | 0.70 | 🟢 Normal | -0.010 |  |
| 2026-12-05 04:07:34 | Rathnapura (Kalu Ganga) | 1.92 | 🟢 Normal | -0.039 |  |
| 2026-12-05 04:06:18 | Pitabeddara (Nilwala Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-05 04:06:16 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-05 04:05:55 | Giriulla (Maha Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-05 04:05:22 | Thawalama (Gin Ganga) | 3.15 | 🟢 Normal | -0.099 |  |
| 2026-12-05 04:05:20 | Manampitiya (Mahaweli Ganga) | 2.10 | 🟢 Normal | -0.060 |  |
| 2026-12-05 04:05:10 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-05 04:05:07 | Katharagama (Menik Ganga) | -0.08 | 🟢 Normal | 0.000 |  |
| 2026-12-05 04:05:04 | Hanwella (Kelani Ganga) | 1.97 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 04:04:49 | Padiyathalawa (Maduru Oya) | 2.40 | 🟢 Normal | 0.188 | 🔺 Rising |
| 2026-12-05 04:04:48 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.063 |  |
| 2026-12-05 04:04:47 | Ellagawa (Kalu Ganga) | 5.69 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-05 04:04:19 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.019 | 🔺 Rising |
| 2026-12-05 04:04:09 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 04:03:04 | Siyambalanduwa (Heda Oya) | 1.24 | 🟢 Normal | 0.540 | 🔺 Rising |
| 2026-12-05 04:02:44 | Badalgama (Maha Oya) | 3.79 | 🟢 Normal | 1.003 | 🔺 Rising |
| 2026-12-05 04:02:17 | Dunamale (Aththanagalu Oya) | 2.15 | 🟢 Normal | -0.080 |  |
| 2026-12-05 04:02:04 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-05 04:01:43 | Moragaswewa (Deduru Oya) | 2.49 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-05 04:01:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.12 | 🟡 Alert | -5.873 |  |
| 2026-12-05 04:01:24 | Horowpothana (Yan Oya) | 3.42 | 🟢 Normal | -180.000 |  |
| 2026-12-05 04:01:23 | Horowpothana (Yan Oya) | 3.47 | 🟢 Normal | -180.000 |  |
| 2026-12-05 04:01:22 | Horowpothana (Yan Oya) | 3.52 | 🟢 Normal | -180.000 |  |
| 2026-12-05 04:00:58 | Nakkala (Kumbukkan Oya) | 1.40 | 🟢 Normal | -0.031 |  |
| 2026-12-05 04:00:32 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | -0.045 |  |
| 2026-12-05 04:00:14 | Glencourse (Kelani Ganga) | 10.14 | 🟢 Normal | 0.021 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 04:04:19 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.019 | 🔺 Rising |
| 2026-12-05 01:01:06 | Magura (Kalu Ganga) | 4.47 | 🟡 Alert | -0.032 |  |
| 2026-12-05 04:19:49 | Panadugama (Nilwala Ganga) | 5.13 | 🟡 Alert | -0.038 |  |
| 2026-12-05 04:02:44 | Badalgama (Maha Oya) | 3.79 | 🟢 Normal | 1.003 | 🔺 Rising |
| 2026-12-05 04:03:04 | Siyambalanduwa (Heda Oya) | 1.24 | 🟢 Normal | 0.540 | 🔺 Rising |
| 2026-12-05 04:04:49 | Padiyathalawa (Maduru Oya) | 2.40 | 🟢 Normal | 0.188 | 🔺 Rising |
| 2026-12-05 04:08:12 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.130 | 🔺 Rising |
| 2026-12-05 04:01:43 | Moragaswewa (Deduru Oya) | 2.49 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-04 18:02:27 | Weraganthota (Mahaweli Ganga) | -1.82 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-05 04:04:47 | Ellagawa (Kalu Ganga) | 5.69 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-05 04:05:10 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-05 04:00:14 | Glencourse (Kelani Ganga) | 10.14 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-05 04:05:04 | Hanwella (Kelani Ganga) | 1.97 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 03:06:13 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-05 04:06:16 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-05 04:04:09 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 04:05:55 | Giriulla (Maha Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:06:39 | Galgamuwa (Mee Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-05 04:06:18 | Pitabeddara (Nilwala Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-05 02:15:03 | Baddegama (Gin Ganga) | 2.73 | 🟢 Normal | 0.000 |  |
| 2026-12-05 04:05:07 | Katharagama (Menik Ganga) | -0.08 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:01:02 | Thanthirimale (Malwathu Oya) | 2.01 | 🟢 Normal | 0.000 |  |
| 2026-12-05 03:06:18 | Thanamalwila (Kirindi Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-05 04:30:46 | Urawa (Nilwala Ganga) | 0.92 | 🟢 Normal | -0.007 |  |
| 2026-12-05 04:02:04 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-05 04:08:00 | Holombuwa (Kelani Ganga) | 0.70 | 🟢 Normal | -0.010 |  |
| 2026-12-05 02:05:01 | Putupaula (Kalu Ganga) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-05 04:14:51 | Thaldena (Mahaweli Ganga) | 0.94 | 🟢 Normal | -0.025 |  |
| 2026-12-05 04:00:58 | Nakkala (Kumbukkan Oya) | 1.40 | 🟢 Normal | -0.031 |  |
| 2026-12-05 04:07:34 | Rathnapura (Kalu Ganga) | 1.92 | 🟢 Normal | -0.039 |  |
| 2026-12-05 04:00:32 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | -0.045 |  |
| 2026-12-05 04:05:20 | Manampitiya (Mahaweli Ganga) | 2.10 | 🟢 Normal | -0.060 |  |
| 2026-12-05 04:04:48 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.063 |  |
| 2026-12-05 04:18:05 | Peradeniya (Mahaweli Ganga) | 2.45 | 🟢 Normal | -0.076 |  |
| 2026-12-05 04:02:17 | Dunamale (Aththanagalu Oya) | 2.15 | 🟢 Normal | -0.080 |  |
| 2026-12-05 04:05:22 | Thawalama (Gin Ganga) | 3.15 | 🟢 Normal | -0.099 |  |
| 2026-12-05 04:11:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.12 | 🟢 Normal | -5.873 |  |
| 2026-12-05 03:05:12 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | -36.000 |  |
| 2026-12-05 04:01:24 | Horowpothana (Yan Oya) | 3.42 | 🟢 Normal | -180.000 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)