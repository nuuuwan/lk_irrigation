# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--14_04:29:31-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,969 measurements** from **39** stations.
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
| 2026-12-14 04:29:31 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-12-14 04:23:35 | Badalgama (Maha Oya) | 3.15 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-14 04:21:22 | Panadugama (Nilwala Ganga) | 3.24 | 🟢 Normal | -0.008 |  |
| 2026-12-14 04:12:43 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.118 |  |
| 2026-12-14 04:11:58 | Thaldena (Mahaweli Ganga) | 1.05 | 🟢 Normal | -0.009 |  |
| 2026-12-14 04:09:26 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-14 04:07:20 | Wellawaya (Kirindi Oya) | 0.95 | 🟢 Normal | 0.945 | 🔺 Rising |
| 2026-12-14 04:05:56 | Giriulla (Maha Oya) | 2.14 | 🟢 Normal | 0.087 | 🔺 Rising |
| 2026-12-14 04:05:23 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-14 04:05:20 | Thawalama (Gin Ganga) | 1.78 | 🟢 Normal | -0.019 |  |
| 2026-12-14 04:04:21 | Siyambalanduwa (Heda Oya) | 1.29 | 🟢 Normal | -0.037 |  |
| 2026-12-14 04:04:00 | Katharagama (Menik Ganga) | 0.03 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-14 04:03:52 | Peradeniya (Mahaweli Ganga) | 3.62 | 🟢 Normal | -0.081 |  |
| 2026-12-14 04:03:39 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.94 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-14 04:02:47 | Ellagawa (Kalu Ganga) | 5.65 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-14 04:02:38 | Hanwella (Kelani Ganga) | 2.36 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-14 04:02:23 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 04:02:03 | Glencourse (Kelani Ganga) | 10.55 | 🟢 Normal | -0.117 |  |
| 2026-12-14 04:02:02 | Urawa (Nilwala Ganga) | 0.86 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 04:01:37 | Wellawaya (Kirindi Oya) | 0.86 | 🟢 Normal | 0.945 | 🔺 Rising |
| 2026-12-14 04:01:31 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | -0.010 |  |
| 2026-12-14 04:01:24 | Moragaswewa (Deduru Oya) | 4.12 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 04:01:23 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-14 04:00:54 | Nakkala (Kumbukkan Oya) | 1.58 | 🟢 Normal | -0.021 |  |
| 2026-12-14 04:00:52 | Moraketiya (Walawe Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-14 04:00:49 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.576 | 🔺 Rising |
| 2026-12-14 04:00:48 | Thalgahagoda (Nilwala Ganga) | 0.57 | 🟢 Normal | 0.021 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 03:03:47 | Manampitiya (Mahaweli Ganga) | 3.40 | 🟡 Alert | -0.208 |  |
| 2026-12-14 04:07:20 | Wellawaya (Kirindi Oya) | 0.95 | 🟢 Normal | 0.945 | 🔺 Rising |
| 2026-12-14 04:00:49 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.576 | 🔺 Rising |
| 2026-12-14 04:05:56 | Giriulla (Maha Oya) | 2.14 | 🟢 Normal | 0.087 | 🔺 Rising |
| 2026-12-14 04:02:47 | Ellagawa (Kalu Ganga) | 5.65 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-14 04:02:38 | Hanwella (Kelani Ganga) | 2.36 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-13 18:04:09 | Galgamuwa (Mee Oya) | 1.12 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-14 03:07:38 | Thanamalwila (Kirindi Oya) | 1.34 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-14 03:03:50 | Putupaula (Kalu Ganga) | 0.66 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-14 04:23:35 | Badalgama (Maha Oya) | 3.15 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-14 04:03:39 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.94 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-13 18:04:03 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-14 04:05:23 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-14 04:00:48 | Thalgahagoda (Nilwala Ganga) | 0.57 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-14 04:04:00 | Katharagama (Menik Ganga) | 0.03 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-14 03:01:17 | Padiyathalawa (Maduru Oya) | 1.54 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 03:11:37 | Deraniyagala (Kelani Ganga) | 0.73 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-14 04:02:02 | Urawa (Nilwala Ganga) | 0.86 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 04:01:24 | Moragaswewa (Deduru Oya) | 4.12 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 04:02:23 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 04:29:31 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-12-14 03:05:09 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-14 04:09:26 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-14 04:01:23 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-14 04:00:52 | Moraketiya (Walawe Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-14 04:21:22 | Panadugama (Nilwala Ganga) | 3.24 | 🟢 Normal | -0.008 |  |
| 2026-12-14 04:11:58 | Thaldena (Mahaweli Ganga) | 1.05 | 🟢 Normal | -0.009 |  |
| 2026-12-14 04:01:31 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | -0.010 |  |
| 2026-12-14 03:01:48 | Dunamale (Aththanagalu Oya) | 1.28 | 🟢 Normal | -0.011 |  |
| 2026-12-14 03:13:48 | Holombuwa (Kelani Ganga) | 0.85 | 🟢 Normal | -0.017 |  |
| 2026-12-14 04:05:20 | Thawalama (Gin Ganga) | 1.78 | 🟢 Normal | -0.019 |  |
| 2026-12-14 04:00:54 | Nakkala (Kumbukkan Oya) | 1.58 | 🟢 Normal | -0.021 |  |
| 2026-12-14 04:04:21 | Siyambalanduwa (Heda Oya) | 1.29 | 🟢 Normal | -0.037 |  |
| 2026-12-13 18:02:28 | Thanthirimale (Malwathu Oya) | 2.60 | 🟢 Normal | -0.040 |  |
| 2026-12-14 03:15:28 | Magura (Kalu Ganga) | 3.00 | 🟢 Normal | -0.067 |  |
| 2026-12-14 04:03:52 | Peradeniya (Mahaweli Ganga) | 3.62 | 🟢 Normal | -0.081 |  |
| 2026-12-14 03:08:05 | Rathnapura (Kalu Ganga) | 2.34 | 🟢 Normal | -0.086 |  |
| 2026-12-14 04:02:03 | Glencourse (Kelani Ganga) | 10.55 | 🟢 Normal | -0.117 |  |
| 2026-12-14 04:12:43 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.118 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)