# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--08_02:16:38-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,542 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thalgahagoda — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟡 Moragaswewa — Alert; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 02:16:38 | Baddegama (Gin Ganga) | 2.30 | 🟢 Normal | -0.016 |  |
| 2026-12-08 02:13:02 | Thalgahagoda (Nilwala Ganga) | 1.71 | 🟠 Minor Flood | 0.005 |  |
| 2026-12-08 02:10:50 | Holombuwa (Kelani Ganga) | 1.52 | 🟢 Normal | -0.047 |  |
| 2026-12-08 02:09:08 | Giriulla (Maha Oya) | 3.53 | 🟢 Normal | -0.278 |  |
| 2026-12-08 02:08:15 | Nagalagam Street (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-08 02:07:03 | Nawalapitiya (Mahaweli Ganga) | 1.48 | 🟢 Normal | -0.009 |  |
| 2026-12-08 02:06:19 | Pitabeddara (Nilwala Ganga) | 1.70 | 🟢 Normal | -0.050 |  |
| 2026-12-08 02:05:31 | Thaldena (Mahaweli Ganga) | 1.38 | 🟢 Normal | -0.028 |  |
| 2026-12-08 02:05:24 | Wellawaya (Kirindi Oya) | 1.22 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-08 02:04:52 | Panadugama (Nilwala Ganga) | 5.59 | 🟡 Alert | -0.016 |  |
| 2026-12-08 02:04:52 | Magura (Kalu Ganga) | 1.86 | 🟢 Normal | -0.012 |  |
| 2026-12-08 02:04:44 | Badalgama (Maha Oya) | 4.78 | 🟢 Normal | -0.020 |  |
| 2026-12-08 02:04:44 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | -0.028 |  |
| 2026-12-08 02:04:39 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-08 02:04:38 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-08 02:04:20 | Padiyathalawa (Maduru Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-08 02:04:03 | Urawa (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-08 02:03:58 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-08 02:03:58 | Deraniyagala (Kelani Ganga) | 0.77 | 🟢 Normal | -0.039 |  |
| 2026-12-08 02:03:53 | Siyambalanduwa (Heda Oya) | 2.21 | 🟢 Normal | -0.110 |  |
| 2026-12-08 02:03:36 | Rathnapura (Kalu Ganga) | 1.80 | 🟢 Normal | 0.095 | 🔺 Rising |
| 2026-12-08 02:03:30 | Moraketiya (Walawe Ganga) | 2.74 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-08 02:03:29 | Kithulgala (Kelani Ganga) | 1.93 | 🟢 Normal | -0.030 |  |
| 2026-12-08 02:03:15 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-08 02:03:08 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.03 | 🟢 Normal | -0.020 |  |
| 2026-12-08 02:03:05 | Nakkala (Kumbukkan Oya) | 2.88 | 🟢 Normal | -0.019 |  |
| 2026-12-08 02:02:36 | Hanwella (Kelani Ganga) | 3.23 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-08 02:02:33 | Moragaswewa (Deduru Oya) | 5.00 | 🟡 Alert | 0.021 | 🔺 Rising |
| 2026-12-08 02:02:13 | Glencourse (Kelani Ganga) | 11.30 | 🟢 Normal | -0.050 |  |
| 2026-12-08 02:02:02 | Thanamalwila (Kirindi Oya) | 1.45 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-08 02:01:57 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-12-08 02:01:51 | Peradeniya (Mahaweli Ganga) | 3.60 | 🟢 Normal | -0.030 |  |
| 2026-12-08 02:01:42 | Horowpothana (Yan Oya) | 6.61 | 🟡 Alert | 0.013 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 02:13:02 | Thalgahagoda (Nilwala Ganga) | 1.71 | 🟠 Minor Flood | 0.005 |  |
| 2026-12-08 01:02:03 | Manampitiya (Mahaweli Ganga) | 5.28 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 02:02:33 | Moragaswewa (Deduru Oya) | 5.00 | 🟡 Alert | 0.021 | 🔺 Rising |
| 2026-12-08 02:01:42 | Horowpothana (Yan Oya) | 6.61 | 🟡 Alert | 0.013 | 🔺 Rising |
| 2026-12-08 02:04:52 | Panadugama (Nilwala Ganga) | 5.59 | 🟡 Alert | -0.016 |  |
| 2026-12-07 18:18:38 | Galgamuwa (Mee Oya) | 2.14 | 🟢 Normal | 0.280 | 🔺 Rising |
| 2026-12-08 02:03:36 | Rathnapura (Kalu Ganga) | 1.80 | 🟢 Normal | 0.095 | 🔺 Rising |
| 2026-12-07 18:00:24 | Weraganthota (Mahaweli Ganga) | 3.10 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-08 00:01:45 | Putupaula (Kalu Ganga) | 0.84 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-08 02:03:30 | Moraketiya (Walawe Ganga) | 2.74 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-08 02:02:36 | Hanwella (Kelani Ganga) | 3.23 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-08 02:05:24 | Wellawaya (Kirindi Oya) | 1.22 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-08 02:02:02 | Thanamalwila (Kirindi Oya) | 1.45 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-08 02:03:15 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-08 02:04:39 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-08 01:02:15 | Ellagawa (Kalu Ganga) | 5.50 | 🟢 Normal | 0.000 |  |
| 2026-12-08 02:04:20 | Padiyathalawa (Maduru Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-08 02:08:15 | Nagalagam Street (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-08 02:03:58 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-08 02:04:03 | Urawa (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-08 02:07:03 | Nawalapitiya (Mahaweli Ganga) | 1.48 | 🟢 Normal | -0.009 |  |
| 2026-12-08 02:01:57 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-12-08 02:04:52 | Magura (Kalu Ganga) | 1.86 | 🟢 Normal | -0.012 |  |
| 2026-12-08 02:16:38 | Baddegama (Gin Ganga) | 2.30 | 🟢 Normal | -0.016 |  |
| 2026-12-08 02:03:05 | Nakkala (Kumbukkan Oya) | 2.88 | 🟢 Normal | -0.019 |  |
| 2026-12-08 02:04:44 | Badalgama (Maha Oya) | 4.78 | 🟢 Normal | -0.020 |  |
| 2026-12-07 18:01:47 | Thanthirimale (Malwathu Oya) | 1.81 | 🟢 Normal | -0.020 |  |
| 2026-12-08 02:03:08 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.03 | 🟢 Normal | -0.020 |  |
| 2026-12-08 02:05:31 | Thaldena (Mahaweli Ganga) | 1.38 | 🟢 Normal | -0.028 |  |
| 2026-12-08 02:04:44 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | -0.028 |  |
| 2026-12-08 02:01:51 | Peradeniya (Mahaweli Ganga) | 3.60 | 🟢 Normal | -0.030 |  |
| 2026-12-08 02:03:29 | Kithulgala (Kelani Ganga) | 1.93 | 🟢 Normal | -0.030 |  |
| 2026-12-08 02:03:58 | Deraniyagala (Kelani Ganga) | 0.77 | 🟢 Normal | -0.039 |  |
| 2026-12-08 02:10:50 | Holombuwa (Kelani Ganga) | 1.52 | 🟢 Normal | -0.047 |  |
| 2026-12-08 02:02:13 | Glencourse (Kelani Ganga) | 11.30 | 🟢 Normal | -0.050 |  |
| 2026-12-08 02:06:19 | Pitabeddara (Nilwala Ganga) | 1.70 | 🟢 Normal | -0.050 |  |
| 2026-12-08 02:03:53 | Siyambalanduwa (Heda Oya) | 2.21 | 🟢 Normal | -0.110 |  |
| 2026-12-08 01:03:29 | Dunamale (Aththanagalu Oya) | 2.28 | 🟢 Normal | -0.114 |  |
| 2026-12-08 02:09:08 | Giriulla (Maha Oya) | 3.53 | 🟢 Normal | -0.278 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)