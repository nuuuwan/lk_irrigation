# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--11_23:34:07-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,993 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thanthirimale — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 23:34:07 | Panadugama (Nilwala Ganga) | 3.53 | 🟢 Normal | -0.007 |  |
| 2026-12-11 23:13:01 | Moraketiya (Walawe Ganga) | 1.08 | 🟢 Normal | -0.005 |  |
| 2026-12-11 23:10:32 | Horowpothana (Yan Oya) | 2.38 | 🟢 Normal | -0.010 |  |
| 2026-12-11 23:10:15 | Thaldena (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-11 23:09:49 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-11 23:08:27 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-11 23:06:26 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-11 23:06:24 | Giriulla (Maha Oya) | 1.90 | 🟢 Normal | -0.020 |  |
| 2026-12-11 23:05:57 | Magura (Kalu Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-11 23:05:37 | Holombuwa (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 23:05:04 | Rathnapura (Kalu Ganga) | 1.42 | 🟢 Normal | -0.030 |  |
| 2026-12-11 23:05:03 | Peradeniya (Mahaweli Ganga) | 3.46 | 🟢 Normal | 0.225 | 🔺 Rising |
| 2026-12-11 23:04:45 | Thawalama (Gin Ganga) | 1.89 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 23:04:04 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-11 23:04:03 | Hanwella (Kelani Ganga) | 1.50 | 🟢 Normal | -0.042 |  |
| 2026-12-11 23:03:41 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | -0.020 |  |
| 2026-12-11 23:03:37 | Baddegama (Gin Ganga) | 1.17 | 🟢 Normal | -0.021 |  |
| 2026-12-11 23:03:34 | Katharagama (Menik Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-11 23:03:01 | Moragaswewa (Deduru Oya) | 1.80 | 🟢 Normal | -0.020 |  |
| 2026-12-11 23:02:58 | Badalgama (Maha Oya) | 3.10 | 🟢 Normal | -0.010 |  |
| 2026-12-11 23:02:48 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | -0.010 |  |
| 2026-12-11 23:02:48 | Dunamale (Aththanagalu Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-11 23:02:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.20 | 🟢 Normal | -0.023 |  |
| 2026-12-11 23:02:29 | Wellawaya (Kirindi Oya) | 1.03 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 23:02:24 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | -0.010 |  |
| 2026-12-11 23:02:23 | Peradeniya (Mahaweli Ganga) | 3.45 | 🟢 Normal | 0.225 | 🔺 Rising |
| 2026-12-11 23:02:22 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 23:02:15 | Putupaula (Kalu Ganga) | 0.47 | 🟢 Normal | -0.070 |  |
| 2026-12-11 23:02:09 | Thanamalwila (Kirindi Oya) | 1.07 | 🟢 Normal | -0.010 |  |
| 2026-12-11 23:01:51 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 23:01:34 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-11 23:01:27 | Glencourse (Kelani Ganga) | 9.72 | 🟢 Normal | -0.011 |  |
| 2026-12-11 23:01:17 | Ellagawa (Kalu Ganga) | 4.96 | 🟢 Normal | 0.000 |  |
| 2026-12-11 23:01:15 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | -0.010 |  |
| 2026-12-11 23:01:12 | Nakkala (Kumbukkan Oya) | 1.60 | 🟢 Normal | -0.010 |  |
| 2026-12-11 23:01:07 | Manampitiya (Mahaweli Ganga) | 3.56 | 🟡 Alert | -0.021 |  |
| 2026-12-11 23:00:23 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 18:00:40 | Thanthirimale (Malwathu Oya) | 7.07 | 🟠 Minor Flood | -0.021 |  |
| 2026-12-11 23:01:07 | Manampitiya (Mahaweli Ganga) | 3.56 | 🟡 Alert | -0.021 |  |
| 2026-12-11 23:05:03 | Peradeniya (Mahaweli Ganga) | 3.46 | 🟢 Normal | 0.225 | 🔺 Rising |
| 2026-12-11 23:01:34 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-11 23:01:51 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 23:04:45 | Thawalama (Gin Ganga) | 1.89 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 23:02:29 | Wellawaya (Kirindi Oya) | 1.03 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 23:04:04 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-11 23:02:22 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 23:05:57 | Magura (Kalu Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-11 23:01:17 | Ellagawa (Kalu Ganga) | 4.96 | 🟢 Normal | 0.000 |  |
| 2026-12-11 23:02:48 | Dunamale (Aththanagalu Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-11 23:10:15 | Thaldena (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-11 23:03:34 | Katharagama (Menik Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-11 23:05:37 | Holombuwa (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 23:09:49 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-11 23:13:01 | Moraketiya (Walawe Ganga) | 1.08 | 🟢 Normal | -0.005 |  |
| 2026-12-11 23:34:07 | Panadugama (Nilwala Ganga) | 3.53 | 🟢 Normal | -0.007 |  |
| 2026-12-11 23:10:32 | Horowpothana (Yan Oya) | 2.38 | 🟢 Normal | -0.010 |  |
| 2026-12-11 23:02:09 | Thanamalwila (Kirindi Oya) | 1.07 | 🟢 Normal | -0.010 |  |
| 2026-12-11 23:01:12 | Nakkala (Kumbukkan Oya) | 1.60 | 🟢 Normal | -0.010 |  |
| 2026-12-11 23:01:15 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | -0.010 |  |
| 2026-12-11 23:00:23 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-11 23:06:26 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-11 23:02:48 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | -0.010 |  |
| 2026-12-11 23:02:58 | Badalgama (Maha Oya) | 3.10 | 🟢 Normal | -0.010 |  |
| 2026-12-11 23:02:24 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | -0.010 |  |
| 2026-12-11 23:01:27 | Glencourse (Kelani Ganga) | 9.72 | 🟢 Normal | -0.011 |  |
| 2026-12-11 23:03:41 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | -0.020 |  |
| 2026-12-11 23:03:01 | Moragaswewa (Deduru Oya) | 1.80 | 🟢 Normal | -0.020 |  |
| 2026-12-11 23:06:24 | Giriulla (Maha Oya) | 1.90 | 🟢 Normal | -0.020 |  |
| 2026-12-11 23:03:37 | Baddegama (Gin Ganga) | 1.17 | 🟢 Normal | -0.021 |  |
| 2026-12-11 23:02:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.20 | 🟢 Normal | -0.023 |  |
| 2026-12-11 22:07:31 | Thalgahagoda (Nilwala Ganga) | 0.86 | 🟢 Normal | -0.029 |  |
| 2026-12-11 23:05:04 | Rathnapura (Kalu Ganga) | 1.42 | 🟢 Normal | -0.030 |  |
| 2026-12-11 23:04:03 | Hanwella (Kelani Ganga) | 1.50 | 🟢 Normal | -0.042 |  |
| 2026-12-11 18:01:42 | Weraganthota (Mahaweli Ganga) | -0.24 | 🟢 Normal | -0.049 |  |
| 2026-12-11 18:02:53 | Galgamuwa (Mee Oya) | 1.68 | 🟢 Normal | -0.054 |  |
| 2026-12-11 23:02:15 | Putupaula (Kalu Ganga) | 0.47 | 🟢 Normal | -0.070 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)