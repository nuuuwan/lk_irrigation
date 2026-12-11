# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--11_22:06:57-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,948 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thanthirimale — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **27** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 22:06:57 | Baddegama (Gin Ganga) | 1.19 | 🟢 Normal | -0.021 |  |
| 2026-12-11 22:06:55 | Hanwella (Kelani Ganga) | 1.54 | 🟢 Normal | -0.038 |  |
| 2026-12-11 22:06:31 | Pitabeddara (Nilwala Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-11 22:06:03 | Thawalama (Gin Ganga) | 1.88 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-11 22:05:16 | Rathnapura (Kalu Ganga) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-11 22:05:13 | Thaldena (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-11 22:05:09 | Holombuwa (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-11 22:05:08 | Glencourse (Kelani Ganga) | 9.73 | 🟢 Normal | 0.000 |  |
| 2026-12-11 22:04:30 | Katharagama (Menik Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-11 22:04:24 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-11 22:03:46 | Badalgama (Maha Oya) | 3.11 | 🟢 Normal | -0.010 |  |
| 2026-12-11 22:03:40 | Manampitiya (Mahaweli Ganga) | 3.58 | 🟡 Alert | -0.020 |  |
| 2026-12-11 22:03:32 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-11 22:03:25 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 22:03:14 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 22:03:14 | Moragaswewa (Deduru Oya) | 1.82 | 🟢 Normal | -0.022 |  |
| 2026-12-11 22:02:20 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 22:02:18 | Putupaula (Kalu Ganga) | 0.54 | 🟢 Normal | -0.063 |  |
| 2026-12-11 22:02:15 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-11 22:02:13 | Padiyathalawa (Maduru Oya) | 1.20 | 🟢 Normal | -0.011 |  |
| 2026-12-11 22:02:00 | Dunamale (Aththanagalu Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-11 22:01:11 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | -0.020 |  |
| 2026-12-11 22:01:09 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-11 22:01:07 | Ellagawa (Kalu Ganga) | 4.96 | 🟢 Normal | -0.010 |  |
| 2026-12-11 22:00:51 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-11 22:00:41 | Nakkala (Kumbukkan Oya) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-11 22:00:23 | Siyambalanduwa (Heda Oya) | 1.13 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 18:00:40 | Thanthirimale (Malwathu Oya) | 7.07 | 🟠 Minor Flood | -0.021 |  |
| 2026-12-11 22:03:40 | Manampitiya (Mahaweli Ganga) | 3.58 | 🟡 Alert | -0.020 |  |
| 2026-12-11 22:04:24 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-11 22:03:32 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-11 22:06:03 | Thawalama (Gin Ganga) | 1.88 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-11 22:05:13 | Thaldena (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-11 22:03:14 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 22:00:41 | Nakkala (Kumbukkan Oya) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:05:44 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-11 22:02:20 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 22:06:31 | Pitabeddara (Nilwala Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-11 22:03:25 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 22:02:15 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-11 22:05:08 | Glencourse (Kelani Ganga) | 9.73 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:13:56 | Moraketiya (Walawe Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-11 22:02:00 | Dunamale (Aththanagalu Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-11 22:04:30 | Katharagama (Menik Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:05:09 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-11 22:01:09 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:08:25 | Magura (Kalu Ganga) | 1.44 | 🟢 Normal | -0.009 |  |
| 2026-12-11 22:05:16 | Rathnapura (Kalu Ganga) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-11 22:03:46 | Badalgama (Maha Oya) | 3.11 | 🟢 Normal | -0.010 |  |
| 2026-12-11 22:05:09 | Holombuwa (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-11 22:01:07 | Ellagawa (Kalu Ganga) | 4.96 | 🟢 Normal | -0.010 |  |
| 2026-12-11 22:00:23 | Siyambalanduwa (Heda Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-11 21:04:12 | Giriulla (Maha Oya) | 1.94 | 🟢 Normal | -0.010 |  |
| 2026-12-11 21:02:03 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.24 | 🟢 Normal | -0.010 |  |
| 2026-12-11 22:02:13 | Padiyathalawa (Maduru Oya) | 1.20 | 🟢 Normal | -0.011 |  |
| 2026-12-11 22:01:11 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | -0.020 |  |
| 2026-12-11 21:01:07 | Peradeniya (Mahaweli Ganga) | 3.38 | 🟢 Normal | -0.021 |  |
| 2026-12-11 22:06:57 | Baddegama (Gin Ganga) | 1.19 | 🟢 Normal | -0.021 |  |
| 2026-12-11 22:03:14 | Moragaswewa (Deduru Oya) | 1.82 | 🟢 Normal | -0.022 |  |
| 2026-12-11 21:05:45 | Thalgahagoda (Nilwala Ganga) | 0.89 | 🟢 Normal | -0.028 |  |
| 2026-12-11 22:06:55 | Hanwella (Kelani Ganga) | 1.54 | 🟢 Normal | -0.038 |  |
| 2026-12-11 21:01:26 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | -0.045 |  |
| 2026-12-11 18:01:42 | Weraganthota (Mahaweli Ganga) | -0.24 | 🟢 Normal | -0.049 |  |
| 2026-12-11 18:02:53 | Galgamuwa (Mee Oya) | 1.68 | 🟢 Normal | -0.054 |  |
| 2026-12-11 22:02:18 | Putupaula (Kalu Ganga) | 0.54 | 🟢 Normal | -0.063 |  |
| 2026-12-11 21:12:52 | Panadugama (Nilwala Ganga) | 3.55 | 🟢 Normal | -1.122 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)