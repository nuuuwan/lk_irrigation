# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--08_09:09:41-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,809 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thalgahagoda — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟡 Moragaswewa — Alert; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 09:09:41 | Katharagama (Menik Ganga) | 0.59 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-08 09:08:48 | Urawa (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.014 |  |
| 2026-12-08 09:08:16 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | -0.037 |  |
| 2026-12-08 09:08:16 | Holombuwa (Kelani Ganga) | 1.34 | 🟢 Normal | -0.157 |  |
| 2026-12-08 09:07:49 | Rathnapura (Kalu Ganga) | 1.90 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-08 09:07:05 | Galgamuwa (Mee Oya) | 4.21 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 09:06:56 | Badalgama (Maha Oya) | 4.00 | 🟢 Normal | -0.069 |  |
| 2026-12-08 09:06:35 | Manampitiya (Mahaweli Ganga) | 5.05 | 🟠 Minor Flood | -0.030 |  |
| 2026-12-08 09:06:25 | Padiyathalawa (Maduru Oya) | 3.10 | 🟢 Normal | 0.380 | 🔺 Rising |
| 2026-12-08 09:06:11 | Peradeniya (Mahaweli Ganga) | 3.24 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-08 09:05:54 | Magura (Kalu Ganga) | 1.82 | 🟢 Normal | -0.011 |  |
| 2026-12-08 09:05:38 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 09:05:30 | Glencourse (Kelani Ganga) | 10.77 | 🟢 Normal | -0.059 |  |
| 2026-12-08 09:05:25 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | -0.040 |  |
| 2026-12-08 09:05:03 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 09:05:03 | Thaldena (Mahaweli Ganga) | 1.44 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-08 09:04:39 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-08 09:04:25 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | -0.083 |  |
| 2026-12-08 09:03:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.66 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-08 09:03:42 | Thawalama (Gin Ganga) | 1.94 | 🟢 Normal | -0.013 |  |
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
| 2026-12-08 09:05:03 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 09:06:35 | Manampitiya (Mahaweli Ganga) | 5.05 | 🟠 Minor Flood | -0.030 |  |
| 2026-12-08 09:01:39 | Moragaswewa (Deduru Oya) | 5.24 | 🟡 Alert | 0.041 | 🔺 Rising |
| 2026-12-08 09:03:25 | Horowpothana (Yan Oya) | 6.85 | 🟡 Alert | 0.039 | 🔺 Rising |
| 2026-12-08 09:03:02 | Panadugama (Nilwala Ganga) | 5.25 | 🟡 Alert | -0.049 |  |
| 2026-12-08 09:06:25 | Padiyathalawa (Maduru Oya) | 3.10 | 🟢 Normal | 0.380 | 🔺 Rising |
| 2026-12-08 09:02:00 | Weraganthota (Mahaweli Ganga) | 0.49 | 🟢 Normal | 0.175 | 🔺 Rising |
| 2026-12-08 09:01:16 | Thanthirimale (Malwathu Oya) | 2.98 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-08 09:06:11 | Peradeniya (Mahaweli Ganga) | 3.24 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-08 09:05:03 | Thaldena (Mahaweli Ganga) | 1.44 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-08 09:03:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.66 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-08 09:09:41 | Katharagama (Menik Ganga) | 0.59 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-08 09:02:46 | Moraketiya (Walawe Ganga) | 1.95 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-08 09:02:29 | Pitabeddara (Nilwala Ganga) | 1.58 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-08 09:01:56 | Wellawaya (Kirindi Oya) | 1.18 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 09:05:38 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 09:07:05 | Galgamuwa (Mee Oya) | 4.21 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 09:07:49 | Rathnapura (Kalu Ganga) | 1.90 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-08 08:11:43 | Yaka Wewa (Ma Oya) | 0.66 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-08 09:03:06 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-08 09:02:40 | Ellagawa (Kalu Ganga) | 5.37 | 🟢 Normal | 0.000 |  |
| 2026-12-08 08:07:48 | Baddegama (Gin Ganga) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-12-08 09:04:39 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-08 09:03:36 | Nawalapitiya (Mahaweli Ganga) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-08 09:03:05 | Siyambalanduwa (Heda Oya) | 1.76 | 🟢 Normal | -0.010 |  |
| 2026-12-08 09:02:24 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | -0.011 |  |
| 2026-12-08 09:05:54 | Magura (Kalu Ganga) | 1.82 | 🟢 Normal | -0.011 |  |
| 2026-12-08 09:03:42 | Thawalama (Gin Ganga) | 1.94 | 🟢 Normal | -0.013 |  |
| 2026-12-08 09:08:48 | Urawa (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.014 |  |
| 2026-12-08 09:08:16 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | -0.037 |  |
| 2026-12-08 09:05:25 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | -0.040 |  |
| 2026-12-08 09:01:00 | Nagalagam Street (Kelani Ganga) | 0.35 | 🟢 Normal | -0.045 |  |
| 2026-12-08 09:03:28 | Giriulla (Maha Oya) | 2.90 | 🟢 Normal | -0.050 |  |
| 2026-12-08 09:05:30 | Glencourse (Kelani Ganga) | 10.77 | 🟢 Normal | -0.059 |  |
| 2026-12-08 09:03:33 | Hanwella (Kelani Ganga) | 2.84 | 🟢 Normal | -0.060 |  |
| 2026-12-08 09:06:56 | Badalgama (Maha Oya) | 4.00 | 🟢 Normal | -0.069 |  |
| 2026-12-08 09:04:25 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | -0.083 |  |
| 2026-12-08 09:08:16 | Holombuwa (Kelani Ganga) | 1.34 | 🟢 Normal | -0.157 |  |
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

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)