# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--10_23:31:24-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,098 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 23:31:24 | Thaldena (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.007 |  |
| 2026-12-10 23:29:10 | Pitabeddara (Nilwala Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:25:48 | Holombuwa (Kelani Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:25:12 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-10 23:15:52 | Baddegama (Gin Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:10:39 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:07:16 | Magura (Kalu Ganga) | 1.78 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-10 23:06:32 | Rathnapura (Kalu Ganga) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-10 23:06:26 | Dunamale (Aththanagalu Oya) | 1.64 | 🟢 Normal | -0.021 |  |
| 2026-12-10 23:05:59 | Katharagama (Menik Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:05:38 | Holombuwa (Kelani Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:05:04 | Badalgama (Maha Oya) | 3.52 | 🟢 Normal | -0.040 |  |
| 2026-12-10 23:04:56 | Giriulla (Maha Oya) | 2.38 | 🟢 Normal | -0.039 |  |
| 2026-12-10 23:04:46 | Peradeniya (Mahaweli Ganga) | 3.06 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:04:32 | Thawalama (Gin Ganga) | 1.68 | 🟢 Normal | -0.020 |  |
| 2026-12-10 23:04:29 | Moragaswewa (Deduru Oya) | 4.32 | 🟢 Normal | -0.010 |  |
| 2026-12-10 23:04:22 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:04:19 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 23:04:11 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | -0.011 |  |
| 2026-12-10 23:04:07 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | -0.020 |  |
| 2026-12-10 23:04:05 | Hanwella (Kelani Ganga) | 1.92 | 🟢 Normal | -0.021 |  |
| 2026-12-10 23:03:43 | Kuda Oya (Kirindi Oya) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:02:29 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-10 23:02:19 | Katharagama (Menik Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:01:56 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:01:36 | Nawalapitiya (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:01:29 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:01:26 | Siyambalanduwa (Heda Oya) | 1.33 | 🟢 Normal | -0.020 |  |
| 2026-12-10 23:01:24 | Manampitiya (Mahaweli Ganga) | 4.49 | 🟠 Minor Flood | -0.114 |  |
| 2026-12-10 23:01:21 | Ellagawa (Kalu Ganga) | 5.25 | 🟢 Normal | -0.030 |  |
| 2026-12-10 23:01:18 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.020 |  |
| 2026-12-10 23:01:12 | Glencourse (Kelani Ganga) | 10.05 | 🟢 Normal | -0.040 |  |
| 2026-12-10 23:00:10 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 23:01:24 | Manampitiya (Mahaweli Ganga) | 4.49 | 🟠 Minor Flood | -0.114 |  |
| 2026-12-10 18:04:57 | Thanthirimale (Malwathu Oya) | 6.75 | 🟡 Alert | 0.087 | 🔺 Rising |
| 2026-12-10 23:25:12 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-10 23:02:29 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-10 23:07:16 | Magura (Kalu Ganga) | 1.78 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-10 23:04:19 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 23:00:10 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:00:47 | Nakkala (Kumbukkan Oya) | 1.88 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:01:36 | Nawalapitiya (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:10:39 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:29:10 | Pitabeddara (Nilwala Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:15:52 | Baddegama (Gin Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:01:56 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:01:29 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:05:59 | Katharagama (Menik Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:25:48 | Holombuwa (Kelani Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:04:46 | Peradeniya (Mahaweli Ganga) | 3.06 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:04:22 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:03:43 | Kuda Oya (Kirindi Oya) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-10 23:31:24 | Thaldena (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.007 |  |
| 2026-12-10 23:04:29 | Moragaswewa (Deduru Oya) | 4.32 | 🟢 Normal | -0.010 |  |
| 2026-12-10 23:06:32 | Rathnapura (Kalu Ganga) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-10 23:04:11 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | -0.011 |  |
| 2026-12-10 22:01:46 | Panadugama (Nilwala Ganga) | 3.81 | 🟢 Normal | -0.012 |  |
| 2026-12-10 22:23:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.16 | 🟢 Normal | -0.016 |  |
| 2026-12-10 23:04:32 | Thawalama (Gin Ganga) | 1.68 | 🟢 Normal | -0.020 |  |
| 2026-12-10 23:01:26 | Siyambalanduwa (Heda Oya) | 1.33 | 🟢 Normal | -0.020 |  |
| 2026-12-10 23:01:18 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.020 |  |
| 2026-12-10 23:04:07 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | -0.020 |  |
| 2026-12-10 23:04:05 | Hanwella (Kelani Ganga) | 1.92 | 🟢 Normal | -0.021 |  |
| 2026-12-10 23:06:26 | Dunamale (Aththanagalu Oya) | 1.64 | 🟢 Normal | -0.021 |  |
| 2026-12-10 23:01:21 | Ellagawa (Kalu Ganga) | 5.25 | 🟢 Normal | -0.030 |  |
| 2026-12-10 23:04:56 | Giriulla (Maha Oya) | 2.38 | 🟢 Normal | -0.039 |  |
| 2026-12-10 23:05:04 | Badalgama (Maha Oya) | 3.52 | 🟢 Normal | -0.040 |  |
| 2026-12-10 23:01:12 | Glencourse (Kelani Ganga) | 10.05 | 🟢 Normal | -0.040 |  |
| 2026-12-10 18:06:31 | Galgamuwa (Mee Oya) | 2.40 | 🟢 Normal | -0.057 |  |
| 2026-12-10 22:09:40 | Horowpothana (Yan Oya) | 3.51 | 🟢 Normal | -0.124 |  |
| 2026-12-10 22:09:07 | Putupaula (Kalu Ganga) | 0.43 | 🟢 Normal | -0.126 |  |
| 2026-12-10 13:04:00 | Weraganthota (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.203 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)