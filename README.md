# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--25_15:12:05-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,254 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 15:12:05 | Norwood (Kelani Ganga) | 0.76 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-25 15:10:44 | Padiyathalawa (Maduru Oya) | 3.70 | 🟢 Normal | -0.460 |  |
| 2026-12-25 15:10:01 | Thalgahagoda (Nilwala Ganga) | 0.96 | 🟢 Normal | -0.036 |  |
| 2026-12-25 15:09:54 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | -0.009 |  |
| 2026-12-25 15:08:37 | Baddegama (Gin Ganga) | 1.95 | 🟢 Normal | -0.035 |  |
| 2026-12-25 15:08:32 | Glencourse (Kelani Ganga) | 9.12 | 🟢 Normal | -0.018 |  |
| 2026-12-25 15:08:25 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-25 15:07:13 | Rathnapura (Kalu Ganga) | 1.10 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-25 15:06:19 | Panadugama (Nilwala Ganga) | 3.78 | 🟢 Normal | -0.086 |  |
| 2026-12-25 15:06:11 | Katharagama (Menik Ganga) | 0.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 15:05:58 | Urawa (Nilwala Ganga) | 0.76 | 🟢 Normal | -0.010 |  |
| 2026-12-25 15:04:57 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-25 15:04:23 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-25 15:04:11 | Putupaula (Kalu Ganga) | 0.56 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-25 15:04:08 | Kithulgala (Kelani Ganga) | 1.48 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 15:03:54 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-25 15:03:26 | Moraketiya (Walawe Ganga) | 1.05 | 🟢 Normal | -0.049 |  |
| 2026-12-25 15:03:26 | Nakkala (Kumbukkan Oya) | 1.72 | 🟢 Normal | -0.038 |  |
| 2026-12-25 15:03:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.64 | 🟢 Normal | -0.020 |  |
| 2026-12-25 15:03:12 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-25 15:03:11 | Ellagawa (Kalu Ganga) | 4.63 | 🟢 Normal | 0.000 |  |
| 2026-12-25 15:02:51 | Manampitiya (Mahaweli Ganga) | 3.73 | 🟡 Alert | 0.000 |  |
| 2026-12-25 15:02:38 | Wellawaya (Kirindi Oya) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-12-25 15:02:34 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-25 15:02:26 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 15:02:25 | Magura (Kalu Ganga) | 1.75 | 🟢 Normal | -0.012 |  |
| 2026-12-25 15:02:03 | Galgamuwa (Mee Oya) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-25 15:01:54 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 15:01:37 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-25 15:01:29 | Weraganthota (Mahaweli Ganga) | 1.40 | 🟢 Normal | -0.125 |  |
| 2026-12-25 15:01:26 | Thaldena (Mahaweli Ganga) | 1.14 | 🟢 Normal | -0.085 |  |
| 2026-12-25 15:01:25 | Peradeniya (Mahaweli Ganga) | 2.18 | 🟢 Normal | -0.020 |  |
| 2026-12-25 15:01:23 | Thanamalwila (Kirindi Oya) | 1.37 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-25 15:01:14 | Siyambalanduwa (Heda Oya) | 2.75 | 🟢 Normal | 0.310 | 🔺 Rising |
| 2026-12-25 15:01:11 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-25 15:00:20 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 15:02:51 | Manampitiya (Mahaweli Ganga) | 3.73 | 🟡 Alert | 0.000 |  |
| 2026-12-25 15:01:14 | Siyambalanduwa (Heda Oya) | 2.75 | 🟢 Normal | 0.310 | 🔺 Rising |
| 2026-12-25 15:01:23 | Thanamalwila (Kirindi Oya) | 1.37 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-25 15:04:11 | Putupaula (Kalu Ganga) | 0.56 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-25 15:07:13 | Rathnapura (Kalu Ganga) | 1.10 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-25 15:02:34 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-25 15:03:54 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-25 15:01:54 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 15:04:08 | Kithulgala (Kelani Ganga) | 1.48 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 14:05:30 | Moragaswewa (Deduru Oya) | 1.24 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-25 15:12:05 | Norwood (Kelani Ganga) | 0.76 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-25 14:04:05 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 15:01:11 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-25 14:13:32 | Horowpothana (Yan Oya) | 2.23 | 🟢 Normal | 0.000 |  |
| 2026-12-25 15:02:03 | Galgamuwa (Mee Oya) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-25 15:03:12 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-25 15:04:23 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-25 15:03:11 | Ellagawa (Kalu Ganga) | 4.63 | 🟢 Normal | 0.000 |  |
| 2026-12-25 15:01:37 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-25 15:06:11 | Katharagama (Menik Ganga) | 0.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 15:04:57 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-25 15:08:25 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-25 15:02:26 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 15:00:20 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-25 15:09:54 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | -0.009 |  |
| 2026-12-25 15:02:38 | Wellawaya (Kirindi Oya) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-12-25 15:05:58 | Urawa (Nilwala Ganga) | 0.76 | 🟢 Normal | -0.010 |  |
| 2026-12-25 15:02:25 | Magura (Kalu Ganga) | 1.75 | 🟢 Normal | -0.012 |  |
| 2026-12-25 15:08:32 | Glencourse (Kelani Ganga) | 9.12 | 🟢 Normal | -0.018 |  |
| 2026-12-25 15:03:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.64 | 🟢 Normal | -0.020 |  |
| 2026-12-25 15:01:25 | Peradeniya (Mahaweli Ganga) | 2.18 | 🟢 Normal | -0.020 |  |
| 2026-12-25 15:08:37 | Baddegama (Gin Ganga) | 1.95 | 🟢 Normal | -0.035 |  |
| 2026-12-25 15:10:01 | Thalgahagoda (Nilwala Ganga) | 0.96 | 🟢 Normal | -0.036 |  |
| 2026-12-25 15:03:26 | Nakkala (Kumbukkan Oya) | 1.72 | 🟢 Normal | -0.038 |  |
| 2026-12-25 15:03:26 | Moraketiya (Walawe Ganga) | 1.05 | 🟢 Normal | -0.049 |  |
| 2026-12-25 15:01:26 | Thaldena (Mahaweli Ganga) | 1.14 | 🟢 Normal | -0.085 |  |
| 2026-12-25 15:06:19 | Panadugama (Nilwala Ganga) | 3.78 | 🟢 Normal | -0.086 |  |
| 2026-12-25 15:01:29 | Weraganthota (Mahaweli Ganga) | 1.40 | 🟢 Normal | -0.125 |  |
| 2026-12-25 15:10:44 | Padiyathalawa (Maduru Oya) | 3.70 | 🟢 Normal | -0.460 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)