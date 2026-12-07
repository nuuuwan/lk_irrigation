# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_08:19:40-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,868 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Panadugama — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 08:19:40 | Horowpothana (Yan Oya) | 6.10 | 🟡 Alert | 0.034 | 🔺 Rising |
| 2026-12-07 08:15:48 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.039 |  |
| 2026-12-07 08:12:53 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-07 08:12:46 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-07 08:12:06 | Magura (Kalu Ganga) | 2.17 | 🟢 Normal | -0.010 |  |
| 2026-12-07 08:12:02 | Panadugama (Nilwala Ganga) | 6.08 | 🟠 Minor Flood | -0.034 |  |
| 2026-12-07 08:10:28 | Glencourse (Kelani Ganga) | 10.46 | 🟢 Normal | -0.065 |  |
| 2026-12-07 08:09:08 | Holombuwa (Kelani Ganga) | 1.06 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 08:08:24 | Badalgama (Maha Oya) | 3.77 | 🟢 Normal | -0.107 |  |
| 2026-12-07 08:07:02 | Thawalama (Gin Ganga) | 2.40 | 🟢 Normal | -0.298 |  |
| 2026-12-07 08:06:48 | Moraketiya (Walawe Ganga) | 1.93 | 🟢 Normal | 0.000 |  |
| 2026-12-07 08:06:16 | Ellagawa (Kalu Ganga) | 5.04 | 🟢 Normal | -0.999 |  |
| 2026-12-07 08:06:13 | Rathnapura (Kalu Ganga) | 2.03 | 🟢 Normal | -0.047 |  |
| 2026-12-07 08:06:02 | Galgamuwa (Mee Oya) | 1.20 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-07 08:05:51 | Deraniyagala (Kelani Ganga) | 0.86 | 🟢 Normal | 0.106 | 🔺 Rising |
| 2026-12-07 08:05:03 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-07 08:05:00 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-07 08:04:49 | Peradeniya (Mahaweli Ganga) | 4.38 | 🟢 Normal | 0.241 | 🔺 Rising |
| 2026-12-07 08:04:41 | Hanwella (Kelani Ganga) | 2.42 | 🟢 Normal | -0.049 |  |
| 2026-12-07 08:04:39 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | -0.011 |  |
| 2026-12-07 08:04:33 | Nakkala (Kumbukkan Oya) | 2.32 | 🟢 Normal | -0.020 |  |
| 2026-12-07 08:04:12 | Siyambalanduwa (Heda Oya) | 3.86 | 🟢 Normal | -0.020 |  |
| 2026-12-07 08:04:09 | Thalgahagoda (Nilwala Ganga) | 1.65 | 🟡 Alert | 0.009 | 🔺 Rising |
| 2026-12-07 08:03:50 | Wellawaya (Kirindi Oya) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-07 08:03:45 | Putupaula (Kalu Ganga) | 0.86 | 🟢 Normal | -0.030 |  |
| 2026-12-07 08:03:26 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | -0.077 |  |
| 2026-12-07 08:03:25 | Thaldena (Mahaweli Ganga) | 1.58 | 🟢 Normal | -0.051 |  |
| 2026-12-07 08:03:09 | Padiyathalawa (Maduru Oya) | 2.60 | 🟢 Normal | -0.101 |  |
| 2026-12-07 08:02:44 | Nawalapitiya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.297 | 🔺 Rising |
| 2026-12-07 08:02:36 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.40 | 🟢 Normal | -0.010 |  |
| 2026-12-07 08:02:20 | Giriulla (Maha Oya) | 2.51 | 🟢 Normal | -0.090 |  |
| 2026-12-07 08:02:16 | Katharagama (Menik Ganga) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-07 08:02:14 | Yaka Wewa (Ma Oya) | 0.75 | 🟢 Normal | -0.010 |  |
| 2026-12-07 08:02:09 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 08:01:48 | Manampitiya (Mahaweli Ganga) | 4.65 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 08:01:47 | Moragaswewa (Deduru Oya) | 3.80 | 🟢 Normal | -0.080 |  |
| 2026-12-07 08:01:29 | Thanthirimale (Malwathu Oya) | 2.01 | 🟢 Normal | 0.000 |  |
| 2026-12-07 08:01:19 | Pitabeddara (Nilwala Ganga) | 2.00 | 🟢 Normal | -0.105 |  |
| 2026-12-07 08:01:14 | Manampitiya (Mahaweli Ganga) | 4.65 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 08:00:55 | Weraganthota (Mahaweli Ganga) | 1.38 | 🟢 Normal | 0.504 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 08:01:48 | Manampitiya (Mahaweli Ganga) | 4.65 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 08:12:02 | Panadugama (Nilwala Ganga) | 6.08 | 🟠 Minor Flood | -0.034 |  |
| 2026-12-07 08:19:40 | Horowpothana (Yan Oya) | 6.10 | 🟡 Alert | 0.034 | 🔺 Rising |
| 2026-12-07 08:04:09 | Thalgahagoda (Nilwala Ganga) | 1.65 | 🟡 Alert | 0.009 | 🔺 Rising |
| 2026-12-07 08:00:55 | Weraganthota (Mahaweli Ganga) | 1.38 | 🟢 Normal | 0.504 | 🔺 Rising |
| 2026-12-07 08:02:44 | Nawalapitiya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.297 | 🔺 Rising |
| 2026-12-07 08:04:49 | Peradeniya (Mahaweli Ganga) | 4.38 | 🟢 Normal | 0.241 | 🔺 Rising |
| 2026-12-07 08:05:51 | Deraniyagala (Kelani Ganga) | 0.86 | 🟢 Normal | 0.106 | 🔺 Rising |
| 2026-12-07 08:06:02 | Galgamuwa (Mee Oya) | 1.20 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-07 08:09:08 | Holombuwa (Kelani Ganga) | 1.06 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 08:02:09 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 08:12:53 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-07 08:05:03 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-07 08:06:48 | Moraketiya (Walawe Ganga) | 1.93 | 🟢 Normal | 0.000 |  |
| 2026-12-07 08:12:46 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-07 08:02:16 | Katharagama (Menik Ganga) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-07 08:01:29 | Thanthirimale (Malwathu Oya) | 2.01 | 🟢 Normal | 0.000 |  |
| 2026-12-07 08:05:00 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-07 08:03:50 | Wellawaya (Kirindi Oya) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-07 08:12:06 | Magura (Kalu Ganga) | 2.17 | 🟢 Normal | -0.010 |  |
| 2026-12-07 08:02:14 | Yaka Wewa (Ma Oya) | 0.75 | 🟢 Normal | -0.010 |  |
| 2026-12-07 08:02:36 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.40 | 🟢 Normal | -0.010 |  |
| 2026-12-07 08:04:39 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | -0.011 |  |
| 2026-12-07 08:04:33 | Nakkala (Kumbukkan Oya) | 2.32 | 🟢 Normal | -0.020 |  |
| 2026-12-07 08:04:12 | Siyambalanduwa (Heda Oya) | 3.86 | 🟢 Normal | -0.020 |  |
| 2026-12-07 08:03:45 | Putupaula (Kalu Ganga) | 0.86 | 🟢 Normal | -0.030 |  |
| 2026-12-07 08:15:48 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.039 |  |
| 2026-12-07 08:06:13 | Rathnapura (Kalu Ganga) | 2.03 | 🟢 Normal | -0.047 |  |
| 2026-12-07 08:04:41 | Hanwella (Kelani Ganga) | 2.42 | 🟢 Normal | -0.049 |  |
| 2026-12-07 08:03:25 | Thaldena (Mahaweli Ganga) | 1.58 | 🟢 Normal | -0.051 |  |
| 2026-12-07 08:10:28 | Glencourse (Kelani Ganga) | 10.46 | 🟢 Normal | -0.065 |  |
| 2026-12-07 08:03:26 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | -0.077 |  |
| 2026-12-07 08:01:47 | Moragaswewa (Deduru Oya) | 3.80 | 🟢 Normal | -0.080 |  |
| 2026-12-07 08:02:20 | Giriulla (Maha Oya) | 2.51 | 🟢 Normal | -0.090 |  |
| 2026-12-07 08:03:09 | Padiyathalawa (Maduru Oya) | 2.60 | 🟢 Normal | -0.101 |  |
| 2026-12-07 08:01:19 | Pitabeddara (Nilwala Ganga) | 2.00 | 🟢 Normal | -0.105 |  |
| 2026-12-07 08:08:24 | Badalgama (Maha Oya) | 3.77 | 🟢 Normal | -0.107 |  |
| 2026-12-07 08:07:02 | Thawalama (Gin Ganga) | 2.40 | 🟢 Normal | -0.298 |  |
| 2026-12-07 08:06:16 | Ellagawa (Kalu Ganga) | 5.04 | 🟢 Normal | -0.999 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)