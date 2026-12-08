# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--08_09:03:36-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,789 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thalgahagoda — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟡 Moragaswewa — Alert; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **18** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 09:03:36 | Nawalapitiya (Mahaweli Ganga) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-08 09:03:33 | Hanwella (Kelani Ganga) | 2.84 | 🟢 Normal | -0.060 |  |
| 2026-12-08 09:03:28 | Giriulla (Maha Oya) | 2.90 | 🟢 Normal | -0.050 |  |
| 2026-12-08 09:03:25 | Horowpothana (Yan Oya) | 6.85 | 🟡 Alert | 0.039 | 🔺 Rising |
| 2026-12-08 09:03:06 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-08 09:03:05 | Siyambalanduwa (Heda Oya) | 1.76 | 🟢 Normal | -0.010 |  |
| 2026-12-08 09:03:02 | Panadugama (Nilwala Ganga) | 5.25 | 🟡 Alert | -0.049 |  |
| 2026-12-08 09:02:46 | Moraketiya (Walawe Ganga) | 1.95 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-08 09:02:40 | Ellagawa (Kalu Ganga) | 5.37 | 🟢 Normal | 0.000 |  |
| 2026-12-08 09:02:29 | Pitabeddara (Nilwala Ganga) | 1.58 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-08 09:02:28 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-08 09:02:24 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | -0.011 |  |
| 2026-12-08 09:02:03 | Nakkala (Kumbukkan Oya) | 1.97 | 🟢 Normal | -0.166 |  |
| 2026-12-08 09:02:00 | Weraganthota (Mahaweli Ganga) | 0.49 | 🟢 Normal | 0.175 | 🔺 Rising |
| 2026-12-08 09:01:56 | Wellawaya (Kirindi Oya) | 1.18 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 09:01:39 | Moragaswewa (Deduru Oya) | 5.24 | 🟡 Alert | 0.041 | 🔺 Rising |
| 2026-12-08 09:01:16 | Thanthirimale (Malwathu Oya) | 2.98 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-08 09:01:00 | Nagalagam Street (Kelani Ganga) | 0.35 | 🟢 Normal | -0.045 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 08:11:03 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 08:06:00 | Manampitiya (Mahaweli Ganga) | 5.08 | 🟠 Minor Flood | -0.037 |  |
| 2026-12-08 09:01:39 | Moragaswewa (Deduru Oya) | 5.24 | 🟡 Alert | 0.041 | 🔺 Rising |
| 2026-12-08 09:03:25 | Horowpothana (Yan Oya) | 6.85 | 🟡 Alert | 0.039 | 🔺 Rising |
| 2026-12-08 09:03:02 | Panadugama (Nilwala Ganga) | 5.25 | 🟡 Alert | -0.049 |  |
| 2026-12-08 08:03:18 | Padiyathalawa (Maduru Oya) | 2.70 | 🟢 Normal | 0.419 | 🔺 Rising |
| 2026-12-08 09:02:00 | Weraganthota (Mahaweli Ganga) | 0.49 | 🟢 Normal | 0.175 | 🔺 Rising |
| 2026-12-08 08:03:40 | Thaldena (Mahaweli Ganga) | 1.39 | 🟢 Normal | 0.165 | 🔺 Rising |
| 2026-12-08 09:01:16 | Thanthirimale (Malwathu Oya) | 2.98 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-08 08:10:47 | Holombuwa (Kelani Ganga) | 1.49 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-08 08:08:34 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-08 09:02:46 | Moraketiya (Walawe Ganga) | 1.95 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-08 09:02:29 | Pitabeddara (Nilwala Ganga) | 1.58 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-08 09:01:56 | Wellawaya (Kirindi Oya) | 1.18 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 08:06:32 | Galgamuwa (Mee Oya) | 4.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 08:06:32 | Putupaula (Kalu Ganga) | 0.86 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 08:11:43 | Yaka Wewa (Ma Oya) | 0.66 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-08 09:03:06 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-08 09:02:40 | Ellagawa (Kalu Ganga) | 5.37 | 🟢 Normal | 0.000 |  |
| 2026-12-08 08:07:48 | Baddegama (Gin Ganga) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-12-08 08:04:14 | Rathnapura (Kalu Ganga) | 1.89 | 🟢 Normal | 0.000 |  |
| 2026-12-08 08:15:55 | Thawalama (Gin Ganga) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-08 09:02:28 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-08 08:03:44 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.62 | 🟢 Normal | 0.000 |  |
| 2026-12-08 09:03:36 | Nawalapitiya (Mahaweli Ganga) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-08 08:26:21 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-08 09:03:05 | Siyambalanduwa (Heda Oya) | 1.76 | 🟢 Normal | -0.010 |  |
| 2026-12-08 08:12:26 | Magura (Kalu Ganga) | 1.83 | 🟢 Normal | -0.010 |  |
| 2026-12-08 09:02:24 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | -0.011 |  |
| 2026-12-08 08:03:36 | Thanamalwila (Kirindi Oya) | 1.39 | 🟢 Normal | -0.020 |  |
| 2026-12-08 08:06:00 | Peradeniya (Mahaweli Ganga) | 3.18 | 🟢 Normal | -0.020 |  |
| 2026-12-08 08:04:47 | Glencourse (Kelani Ganga) | 10.83 | 🟢 Normal | -0.031 |  |
| 2026-12-08 08:06:43 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.038 |  |
| 2026-12-08 09:01:00 | Nagalagam Street (Kelani Ganga) | 0.35 | 🟢 Normal | -0.045 |  |
| 2026-12-08 08:04:47 | Dunamale (Aththanagalu Oya) | 2.06 | 🟢 Normal | -0.045 |  |
| 2026-12-08 09:03:28 | Giriulla (Maha Oya) | 2.90 | 🟢 Normal | -0.050 |  |
| 2026-12-08 09:03:33 | Hanwella (Kelani Ganga) | 2.84 | 🟢 Normal | -0.060 |  |
| 2026-12-08 08:06:22 | Badalgama (Maha Oya) | 4.07 | 🟢 Normal | -0.072 |  |
| 2026-12-08 09:02:03 | Nakkala (Kumbukkan Oya) | 1.97 | 🟢 Normal | -0.166 |  |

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

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)