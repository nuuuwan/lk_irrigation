# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--10_10:26:21-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,614 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟡 Thanthirimale — Alert; 🟡 Moragaswewa — Alert; 🟡 Horowpothana — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 10:26:21 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-10 10:16:25 | Moragaswewa (Deduru Oya) | 5.20 | 🟡 Alert | -0.324 |  |
| 2026-12-10 10:08:20 | Thaldena (Mahaweli Ganga) | 1.40 | 🟢 Normal | -0.045 |  |
| 2026-12-10 10:08:13 | Rathnapura (Kalu Ganga) | 1.88 | 🟢 Normal | -0.049 |  |
| 2026-12-10 10:07:57 | Badalgama (Maha Oya) | 3.98 | 🟢 Normal | -0.010 |  |
| 2026-12-10 10:06:21 | Thalgahagoda (Nilwala Ganga) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-10 10:05:51 | Thanamalwila (Kirindi Oya) | 1.45 | 🟢 Normal | -0.019 |  |
| 2026-12-10 10:05:41 | Deraniyagala (Kelani Ganga) | 0.67 | 🟢 Normal | -0.048 |  |
| 2026-12-10 10:05:31 | Panadugama (Nilwala Ganga) | 4.02 | 🟢 Normal | -0.020 |  |
| 2026-12-10 10:05:08 | Putupaula (Kalu Ganga) | 0.66 | 🟢 Normal | -0.079 |  |
| 2026-12-10 10:04:58 | Nagalagam Street (Kelani Ganga) | 0.26 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-10 10:04:58 | Dunamale (Aththanagalu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-10 10:04:36 | Padiyathalawa (Maduru Oya) | 1.69 | 🟢 Normal | -0.064 |  |
| 2026-12-10 10:04:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.44 | 🟢 Normal | -0.063 |  |
| 2026-12-10 10:03:59 | Kithulgala (Kelani Ganga) | 1.78 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-12-10 10:03:22 | Baddegama (Gin Ganga) | 1.30 | 🟢 Normal | -0.031 |  |
| 2026-12-10 10:03:19 | Thawalama (Gin Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-10 10:03:16 | Galgamuwa (Mee Oya) | 2.79 | 🟢 Normal | -0.011 |  |
| 2026-12-10 10:03:12 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | -0.010 |  |
| 2026-12-10 10:03:04 | Norwood (Kelani Ganga) | 0.91 | 🟢 Normal | -0.010 |  |
| 2026-12-10 10:03:01 | Glencourse (Kelani Ganga) | 10.43 | 🟢 Normal | -0.011 |  |
| 2026-12-10 10:02:59 | Hanwella (Kelani Ganga) | 2.24 | 🟢 Normal | -0.030 |  |
| 2026-12-10 10:02:42 | Katharagama (Menik Ganga) | 1.87 | 🟢 Normal | 0.000 |  |
| 2026-12-10 10:02:16 | Wellawaya (Kirindi Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-10 10:02:16 | Ellagawa (Kalu Ganga) | 5.71 | 🟢 Normal | -0.038 |  |
| 2026-12-10 10:02:15 | Nakkala (Kumbukkan Oya) | 2.15 | 🟢 Normal | -0.021 |  |
| 2026-12-10 10:02:11 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 10:01:54 | Siyambalanduwa (Heda Oya) | 1.63 | 🟢 Normal | -0.049 |  |
| 2026-12-10 10:01:31 | Weraganthota (Mahaweli Ganga) | 1.96 | 🟢 Normal | 0.315 | 🔺 Rising |
| 2026-12-10 10:01:28 | Thanthirimale (Malwathu Oya) | 5.99 | 🟡 Alert | 0.108 | 🔺 Rising |
| 2026-12-10 10:01:27 | Nawalapitiya (Mahaweli Ganga) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-10 10:01:19 | Giriulla (Maha Oya) | 2.96 | 🟢 Normal | -0.020 |  |
| 2026-12-10 10:01:15 | Horowpothana (Yan Oya) | 6.37 | 🟡 Alert | -0.503 |  |
| 2026-12-10 10:01:13 | Peradeniya (Mahaweli Ganga) | 3.26 | 🟢 Normal | 0.000 |  |
| 2026-12-10 10:01:07 | Holombuwa (Kelani Ganga) | 1.15 | 🟢 Normal | -0.022 |  |
| 2026-12-10 10:00:45 | Pitabeddara (Nilwala Ganga) | 1.29 | 🟢 Normal | -0.011 |  |
| 2026-12-10 10:00:39 | Magura (Kalu Ganga) | 1.52 | 🟢 Normal | -0.011 |  |
| 2026-12-10 10:00:13 | Kuda Oya (Kirindi Oya) | 1.75 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 18:09:04 | Manampitiya (Mahaweli Ganga) | 5.71 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-10 10:01:28 | Thanthirimale (Malwathu Oya) | 5.99 | 🟡 Alert | 0.108 | 🔺 Rising |
| 2026-12-10 10:16:25 | Moragaswewa (Deduru Oya) | 5.20 | 🟡 Alert | -0.324 |  |
| 2026-12-10 10:01:15 | Horowpothana (Yan Oya) | 6.37 | 🟡 Alert | -0.503 |  |
| 2026-12-10 10:01:31 | Weraganthota (Mahaweli Ganga) | 1.96 | 🟢 Normal | 0.315 | 🔺 Rising |
| 2026-12-10 10:03:59 | Kithulgala (Kelani Ganga) | 1.78 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-12-10 10:04:58 | Nagalagam Street (Kelani Ganga) | 0.26 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-10 10:02:11 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 10:04:58 | Dunamale (Aththanagalu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-10 10:02:42 | Katharagama (Menik Ganga) | 1.87 | 🟢 Normal | 0.000 |  |
| 2026-12-10 10:03:19 | Thawalama (Gin Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-10 10:01:13 | Peradeniya (Mahaweli Ganga) | 3.26 | 🟢 Normal | 0.000 |  |
| 2026-12-10 10:26:21 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-10 10:06:21 | Thalgahagoda (Nilwala Ganga) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-10 10:07:57 | Badalgama (Maha Oya) | 3.98 | 🟢 Normal | -0.010 |  |
| 2026-12-10 10:03:12 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | -0.010 |  |
| 2026-12-10 10:01:27 | Nawalapitiya (Mahaweli Ganga) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-10 10:02:16 | Wellawaya (Kirindi Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-10 10:03:04 | Norwood (Kelani Ganga) | 0.91 | 🟢 Normal | -0.010 |  |
| 2026-12-10 10:03:01 | Glencourse (Kelani Ganga) | 10.43 | 🟢 Normal | -0.011 |  |
| 2026-12-10 10:00:39 | Magura (Kalu Ganga) | 1.52 | 🟢 Normal | -0.011 |  |
| 2026-12-10 10:00:45 | Pitabeddara (Nilwala Ganga) | 1.29 | 🟢 Normal | -0.011 |  |
| 2026-12-10 10:03:16 | Galgamuwa (Mee Oya) | 2.79 | 🟢 Normal | -0.011 |  |
| 2026-12-10 10:05:51 | Thanamalwila (Kirindi Oya) | 1.45 | 🟢 Normal | -0.019 |  |
| 2026-12-10 10:05:31 | Panadugama (Nilwala Ganga) | 4.02 | 🟢 Normal | -0.020 |  |
| 2026-12-10 10:00:13 | Kuda Oya (Kirindi Oya) | 1.75 | 🟢 Normal | -0.020 |  |
| 2026-12-10 10:01:19 | Giriulla (Maha Oya) | 2.96 | 🟢 Normal | -0.020 |  |
| 2026-12-10 10:02:15 | Nakkala (Kumbukkan Oya) | 2.15 | 🟢 Normal | -0.021 |  |
| 2026-12-10 10:01:07 | Holombuwa (Kelani Ganga) | 1.15 | 🟢 Normal | -0.022 |  |
| 2026-12-10 10:02:59 | Hanwella (Kelani Ganga) | 2.24 | 🟢 Normal | -0.030 |  |
| 2026-12-10 10:03:22 | Baddegama (Gin Ganga) | 1.30 | 🟢 Normal | -0.031 |  |
| 2026-12-10 10:02:16 | Ellagawa (Kalu Ganga) | 5.71 | 🟢 Normal | -0.038 |  |
| 2026-12-10 10:08:20 | Thaldena (Mahaweli Ganga) | 1.40 | 🟢 Normal | -0.045 |  |
| 2026-12-10 10:05:41 | Deraniyagala (Kelani Ganga) | 0.67 | 🟢 Normal | -0.048 |  |
| 2026-12-10 10:08:13 | Rathnapura (Kalu Ganga) | 1.88 | 🟢 Normal | -0.049 |  |
| 2026-12-10 10:01:54 | Siyambalanduwa (Heda Oya) | 1.63 | 🟢 Normal | -0.049 |  |
| 2026-12-10 10:04:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.44 | 🟢 Normal | -0.063 |  |
| 2026-12-10 10:04:36 | Padiyathalawa (Maduru Oya) | 1.69 | 🟢 Normal | -0.064 |  |
| 2026-12-10 10:05:08 | Putupaula (Kalu Ganga) | 0.66 | 🟢 Normal | -0.079 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)