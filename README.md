# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--10_17:04:37-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,860 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **18** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 17:04:37 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-10 17:04:01 | Wellawaya (Kirindi Oya) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-10 17:03:30 | Galgamuwa (Mee Oya) | 2.46 | 🟢 Normal | -0.036 |  |
| 2026-12-10 17:03:01 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:02:59 | Thanthirimale (Malwathu Oya) | 6.66 | 🟡 Alert | 0.072 | 🔺 Rising |
| 2026-12-10 17:02:50 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.076 |  |
| 2026-12-10 17:02:40 | Thaldena (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-10 17:02:35 | Putupaula (Kalu Ganga) | 0.79 | 🟢 Normal | -0.052 |  |
| 2026-12-10 17:02:34 | Hanwella (Kelani Ganga) | 2.07 | 🟢 Normal | -0.030 |  |
| 2026-12-10 17:02:14 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:02:02 | Glencourse (Kelani Ganga) | 10.24 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 17:01:50 | Thanamalwila (Kirindi Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:01:43 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-10 17:01:40 | Nakkala (Kumbukkan Oya) | 1.96 | 🟢 Normal | -0.020 |  |
| 2026-12-10 17:01:30 | Ellagawa (Kalu Ganga) | 5.42 | 🟢 Normal | -0.021 |  |
| 2026-12-10 17:01:22 | Giriulla (Maha Oya) | 2.65 | 🟢 Normal | -0.050 |  |
| 2026-12-10 17:01:12 | Nawalapitiya (Mahaweli Ganga) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-10 17:00:49 | Siyambalanduwa (Heda Oya) | 1.47 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 18:09:04 | Manampitiya (Mahaweli Ganga) | 5.71 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-10 17:02:59 | Thanthirimale (Malwathu Oya) | 6.66 | 🟡 Alert | 0.072 | 🔺 Rising |
| 2026-12-10 17:01:43 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-10 17:04:37 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-10 16:11:42 | Urawa (Nilwala Ganga) | 0.87 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-10 16:01:12 | Thawalama (Gin Ganga) | 1.71 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-10 17:02:02 | Glencourse (Kelani Ganga) | 10.24 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 16:03:09 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 16:11:32 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:02:14 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:03:01 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-10 16:02:31 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-10 16:06:25 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-10 16:06:30 | Peradeniya (Mahaweli Ganga) | 3.20 | 🟢 Normal | 0.000 |  |
| 2026-12-10 16:04:08 | Kuda Oya (Kirindi Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:01:50 | Thanamalwila (Kirindi Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-10 16:10:34 | Rathnapura (Kalu Ganga) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-12-10 17:04:01 | Wellawaya (Kirindi Oya) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-10 17:02:40 | Thaldena (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-10 17:01:12 | Nawalapitiya (Mahaweli Ganga) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-10 16:00:15 | Pitabeddara (Nilwala Ganga) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-10 16:17:07 | Thalgahagoda (Nilwala Ganga) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-10 16:05:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.30 | 🟢 Normal | -0.019 |  |
| 2026-12-10 17:01:40 | Nakkala (Kumbukkan Oya) | 1.96 | 🟢 Normal | -0.020 |  |
| 2026-12-10 17:00:49 | Siyambalanduwa (Heda Oya) | 1.47 | 🟢 Normal | -0.020 |  |
| 2026-12-10 16:02:09 | Panadugama (Nilwala Ganga) | 3.90 | 🟢 Normal | -0.021 |  |
| 2026-12-10 17:01:30 | Ellagawa (Kalu Ganga) | 5.42 | 🟢 Normal | -0.021 |  |
| 2026-12-10 17:02:34 | Hanwella (Kelani Ganga) | 2.07 | 🟢 Normal | -0.030 |  |
| 2026-12-10 17:03:30 | Galgamuwa (Mee Oya) | 2.46 | 🟢 Normal | -0.036 |  |
| 2026-12-10 16:12:14 | Badalgama (Maha Oya) | 3.80 | 🟢 Normal | -0.037 |  |
| 2026-12-10 16:01:12 | Moragaswewa (Deduru Oya) | 4.46 | 🟢 Normal | -0.041 |  |
| 2026-12-10 17:01:22 | Giriulla (Maha Oya) | 2.65 | 🟢 Normal | -0.050 |  |
| 2026-12-10 17:02:35 | Putupaula (Kalu Ganga) | 0.79 | 🟢 Normal | -0.052 |  |
| 2026-12-10 16:05:08 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | -0.052 |  |
| 2026-12-10 17:02:50 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.076 |  |
| 2026-12-10 16:04:32 | Dunamale (Aththanagalu Oya) | 1.92 | 🟢 Normal | -0.078 |  |
| 2026-12-10 16:02:10 | Katharagama (Menik Ganga) | 1.59 | 🟢 Normal | -0.183 |  |
| 2026-12-10 16:01:00 | Horowpothana (Yan Oya) | 4.50 | 🟢 Normal | -0.200 |  |
| 2026-12-10 13:04:00 | Weraganthota (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.203 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)