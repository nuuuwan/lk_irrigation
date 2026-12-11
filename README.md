# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--11_16:23:53-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,727 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thanthirimale — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 16:23:53 | Panadugama (Nilwala Ganga) | 3.58 | 🟢 Normal | -0.008 |  |
| 2026-12-11 16:19:26 | Thanthirimale (Malwathu Oya) | 7.11 | 🟠 Minor Flood | -0.020 |  |
| 2026-12-11 16:14:53 | Thalgahagoda (Nilwala Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:13:58 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:12:47 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | -0.035 |  |
| 2026-12-11 16:12:34 | Ellagawa (Kalu Ganga) | 5.04 | 🟢 Normal | -0.009 |  |
| 2026-12-11 16:10:36 | Dunamale (Aththanagalu Oya) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:09:34 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:08:44 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | -0.009 |  |
| 2026-12-11 16:08:38 | Thawalama (Gin Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:07:39 | Peradeniya (Mahaweli Ganga) | 3.45 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-11 16:07:23 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:06:14 | Thanamalwila (Kirindi Oya) | 1.15 | 🟢 Normal | -0.020 |  |
| 2026-12-11 16:06:02 | Manampitiya (Mahaweli Ganga) | 3.75 | 🟡 Alert | -0.047 |  |
| 2026-12-11 16:05:19 | Badalgama (Maha Oya) | 3.19 | 🟢 Normal | -0.010 |  |
| 2026-12-11 16:05:07 | Glencourse (Kelani Ganga) | 9.88 | 🟢 Normal | -0.019 |  |
| 2026-12-11 16:04:52 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:04:48 | Holombuwa (Kelani Ganga) | 0.88 | 🟢 Normal | -0.020 |  |
| 2026-12-11 16:04:08 | Siyambalanduwa (Heda Oya) | 1.16 | 🟢 Normal | -0.020 |  |
| 2026-12-11 16:04:03 | Baddegama (Gin Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:03:37 | Katharagama (Menik Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:03:28 | Giriulla (Maha Oya) | 2.01 | 🟢 Normal | -0.010 |  |
| 2026-12-11 16:03:15 | Horowpothana (Yan Oya) | 2.65 | 🟢 Normal | -0.134 |  |
| 2026-12-11 16:03:13 | Thaldena (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:02:57 | Rathnapura (Kalu Ganga) | 1.48 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-11 16:02:54 | Hanwella (Kelani Ganga) | 1.70 | 🟢 Normal | -0.020 |  |
| 2026-12-11 16:02:38 | Moraketiya (Walawe Ganga) | 1.25 | 🟢 Normal | -0.222 |  |
| 2026-12-11 16:02:38 | Kithulgala (Kelani Ganga) | 1.73 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-11 16:02:30 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:02:29 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.29 | 🟢 Normal | -0.010 |  |
| 2026-12-11 16:02:26 | Weraganthota (Mahaweli Ganga) | -0.05 | 🟢 Normal | -0.135 |  |
| 2026-12-11 16:02:09 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:02:07 | Kuda Oya (Kirindi Oya) | 1.65 | 🟢 Normal | -0.010 |  |
| 2026-12-11 16:02:04 | Putupaula (Kalu Ganga) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-11 16:02:02 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | -0.020 |  |
| 2026-12-11 16:01:27 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:01:24 | Moragaswewa (Deduru Oya) | 2.14 | 🟢 Normal | -0.062 |  |
| 2026-12-11 16:00:08 | Wellawaya (Kirindi Oya) | 1.03 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 16:19:26 | Thanthirimale (Malwathu Oya) | 7.11 | 🟠 Minor Flood | -0.020 |  |
| 2026-12-11 16:06:02 | Manampitiya (Mahaweli Ganga) | 3.75 | 🟡 Alert | -0.047 |  |
| 2026-12-11 16:02:57 | Rathnapura (Kalu Ganga) | 1.48 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-11 16:02:38 | Kithulgala (Kelani Ganga) | 1.73 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-11 16:07:39 | Peradeniya (Mahaweli Ganga) | 3.45 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-11 16:00:08 | Wellawaya (Kirindi Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:13:58 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:04:52 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:01:27 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:02:30 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:02:09 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:04:03 | Baddegama (Gin Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:07:23 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:10:36 | Dunamale (Aththanagalu Oya) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:03:13 | Thaldena (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:03:37 | Katharagama (Menik Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:08:38 | Thawalama (Gin Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:14:53 | Thalgahagoda (Nilwala Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:23:53 | Panadugama (Nilwala Ganga) | 3.58 | 🟢 Normal | -0.008 |  |
| 2026-12-11 16:12:34 | Ellagawa (Kalu Ganga) | 5.04 | 🟢 Normal | -0.009 |  |
| 2026-12-11 16:08:44 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | -0.009 |  |
| 2026-12-11 16:03:28 | Giriulla (Maha Oya) | 2.01 | 🟢 Normal | -0.010 |  |
| 2026-12-11 16:05:19 | Badalgama (Maha Oya) | 3.19 | 🟢 Normal | -0.010 |  |
| 2026-12-11 16:02:04 | Putupaula (Kalu Ganga) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-11 16:02:29 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.29 | 🟢 Normal | -0.010 |  |
| 2026-12-11 16:02:07 | Kuda Oya (Kirindi Oya) | 1.65 | 🟢 Normal | -0.010 |  |
| 2026-12-11 15:04:07 | Magura (Kalu Ganga) | 1.47 | 🟢 Normal | -0.011 |  |
| 2026-12-11 16:05:07 | Glencourse (Kelani Ganga) | 9.88 | 🟢 Normal | -0.019 |  |
| 2026-12-11 16:02:02 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | -0.020 |  |
| 2026-12-11 16:06:14 | Thanamalwila (Kirindi Oya) | 1.15 | 🟢 Normal | -0.020 |  |
| 2026-12-11 16:04:08 | Siyambalanduwa (Heda Oya) | 1.16 | 🟢 Normal | -0.020 |  |
| 2026-12-11 16:02:54 | Hanwella (Kelani Ganga) | 1.70 | 🟢 Normal | -0.020 |  |
| 2026-12-11 16:04:48 | Holombuwa (Kelani Ganga) | 0.88 | 🟢 Normal | -0.020 |  |
| 2026-12-11 16:12:47 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | -0.035 |  |
| 2026-12-11 15:03:37 | Galgamuwa (Mee Oya) | 1.81 | 🟢 Normal | -0.047 |  |
| 2026-12-11 16:01:24 | Moragaswewa (Deduru Oya) | 2.14 | 🟢 Normal | -0.062 |  |
| 2026-12-11 16:03:15 | Horowpothana (Yan Oya) | 2.65 | 🟢 Normal | -0.134 |  |
| 2026-12-11 16:02:26 | Weraganthota (Mahaweli Ganga) | -0.05 | 🟢 Normal | -0.135 |  |
| 2026-12-11 16:02:38 | Moraketiya (Walawe Ganga) | 1.25 | 🟢 Normal | -0.222 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)