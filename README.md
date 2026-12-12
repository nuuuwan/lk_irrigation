# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--12_05:16:44-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **340,203 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thanthirimale — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **21** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 05:16:44 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-12 05:14:06 | Magura (Kalu Ganga) | 1.47 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-12 05:11:40 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 05:11:00 | Dunamale (Aththanagalu Oya) | 1.44 | 🟢 Normal | -0.010 |  |
| 2026-12-12 05:10:42 | Moragaswewa (Deduru Oya) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-12 05:09:27 | Katharagama (Menik Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-12 05:09:13 | Baddegama (Gin Ganga) | 1.28 | 🟢 Normal | 0.353 | 🔺 Rising |
| 2026-12-12 05:08:10 | Moraketiya (Walawe Ganga) | 1.07 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 05:06:26 | Holombuwa (Kelani Ganga) | 0.82 | 🟢 Normal | -0.022 |  |
| 2026-12-12 05:06:14 | Thawalama (Gin Ganga) | 1.72 | 🟢 Normal | -0.114 |  |
| 2026-12-12 05:05:20 | Kuda Oya (Kirindi Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-12 05:04:48 | Thaldena (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-12 05:04:46 | Thaldena (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-12 05:04:28 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.030 |  |
| 2026-12-12 05:03:56 | Hanwella (Kelani Ganga) | 1.61 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-12 05:03:43 | Manampitiya (Mahaweli Ganga) | 3.26 | 🟡 Alert | -0.048 |  |
| 2026-12-12 05:03:27 | Peradeniya (Mahaweli Ganga) | 3.37 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-12 05:03:26 | Giriulla (Maha Oya) | 1.78 | 🟢 Normal | -0.010 |  |
| 2026-12-12 05:03:16 | Kithulgala (Kelani Ganga) | 1.59 | 🟢 Normal | -0.226 |  |
| 2026-12-12 05:02:54 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-12 05:02:33 | Siyambalanduwa (Heda Oya) | 1.06 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 18:00:40 | Thanthirimale (Malwathu Oya) | 7.07 | 🟠 Minor Flood | -0.021 |  |
| 2026-12-12 05:03:43 | Manampitiya (Mahaweli Ganga) | 3.26 | 🟡 Alert | -0.048 |  |
| 2026-12-12 05:09:13 | Baddegama (Gin Ganga) | 1.28 | 🟢 Normal | 0.353 | 🔺 Rising |
| 2026-12-12 05:01:40 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.72 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-12 05:00:43 | Thalgahagoda (Nilwala Ganga) | 0.76 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-12 05:16:44 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-12 05:14:06 | Magura (Kalu Ganga) | 1.47 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-12 05:03:56 | Hanwella (Kelani Ganga) | 1.61 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-12 05:03:27 | Peradeniya (Mahaweli Ganga) | 3.37 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-12 05:08:10 | Moraketiya (Walawe Ganga) | 1.07 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 05:11:40 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 05:01:18 | Nakkala (Kumbukkan Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 05:10:42 | Moragaswewa (Deduru Oya) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:31:15 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 05:01:30 | Pitabeddara (Nilwala Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-12 05:02:54 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-12 05:02:09 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:01:15 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-12 05:04:48 | Thaldena (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-12 05:09:27 | Katharagama (Menik Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-12 05:02:06 | Rathnapura (Kalu Ganga) | 1.37 | 🟢 Normal | 0.000 |  |
| 2026-12-12 05:01:46 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-12 05:05:20 | Kuda Oya (Kirindi Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-12 05:01:34 | Thanamalwila (Kirindi Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-12 05:02:33 | Siyambalanduwa (Heda Oya) | 1.06 | 🟢 Normal | -0.010 |  |
| 2026-12-12 05:00:59 | Glencourse (Kelani Ganga) | 9.95 | 🟢 Normal | -0.010 |  |
| 2026-12-12 05:03:26 | Giriulla (Maha Oya) | 1.78 | 🟢 Normal | -0.010 |  |
| 2026-12-12 05:02:09 | Badalgama (Maha Oya) | 3.03 | 🟢 Normal | -0.010 |  |
| 2026-12-12 05:01:48 | Ellagawa (Kalu Ganga) | 4.93 | 🟢 Normal | -0.010 |  |
| 2026-12-12 05:11:00 | Dunamale (Aththanagalu Oya) | 1.44 | 🟢 Normal | -0.010 |  |
| 2026-12-12 03:00:49 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-12 04:03:08 | Horowpothana (Yan Oya) | 2.31 | 🟢 Normal | -0.020 |  |
| 2026-12-12 05:06:26 | Holombuwa (Kelani Ganga) | 0.82 | 🟢 Normal | -0.022 |  |
| 2026-12-12 05:04:28 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.030 |  |
| 2026-12-12 04:53:23 | Panadugama (Nilwala Ganga) | 3.40 | 🟢 Normal | -0.042 |  |
| 2026-12-11 18:01:42 | Weraganthota (Mahaweli Ganga) | -0.24 | 🟢 Normal | -0.049 |  |
| 2026-12-11 18:02:53 | Galgamuwa (Mee Oya) | 1.68 | 🟢 Normal | -0.054 |  |
| 2026-12-12 05:06:14 | Thawalama (Gin Ganga) | 1.72 | 🟢 Normal | -0.114 |  |
| 2026-12-12 05:03:16 | Kithulgala (Kelani Ganga) | 1.59 | 🟢 Normal | -0.226 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)