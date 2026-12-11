# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--11_19:28:42-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,846 measurements** from **39** stations.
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
| 2026-12-11 19:28:42 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.27 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:28:22 | Magura (Kalu Ganga) | 1.45 | 🟢 Normal | -0.004 |  |
| 2026-12-11 19:26:13 | Moragaswewa (Deduru Oya) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:11:42 | Panadugama (Nilwala Ganga) | 3.56 | 🟢 Normal | -0.012 |  |
| 2026-12-11 19:10:01 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:06:45 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:06:20 | Thaldena (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:06:10 | Hanwella (Kelani Ganga) | 1.64 | 🟢 Normal | -0.019 |  |
| 2026-12-11 19:05:54 | Baddegama (Gin Ganga) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-11 19:05:45 | Rathnapura (Kalu Ganga) | 1.49 | 🟢 Normal | -0.009 |  |
| 2026-12-11 19:05:05 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | 0.145 | 🔺 Rising |
| 2026-12-11 19:04:20 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-11 19:04:16 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:03:51 | Dunamale (Aththanagalu Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:03:44 | Giriulla (Maha Oya) | 1.96 | 🟢 Normal | -0.010 |  |
| 2026-12-11 19:03:37 | Siyambalanduwa (Heda Oya) | 1.15 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 19:03:32 | Horowpothana (Yan Oya) | 2.47 | 🟢 Normal | -0.032 |  |
| 2026-12-11 19:03:17 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | -0.031 |  |
| 2026-12-11 19:03:16 | Badalgama (Maha Oya) | 3.15 | 🟢 Normal | -0.021 |  |
| 2026-12-11 19:03:12 | Thalgahagoda (Nilwala Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:03:08 | Manampitiya (Mahaweli Ganga) | 3.65 | 🟡 Alert | -0.031 |  |
| 2026-12-11 19:03:08 | Padiyathalawa (Maduru Oya) | 1.24 | 🟢 Normal | -0.011 |  |
| 2026-12-11 19:03:08 | Moragaswewa (Deduru Oya) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:02:52 | Katharagama (Menik Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:02:52 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:02:51 | Thanamalwila (Kirindi Oya) | 1.11 | 🟢 Normal | -0.011 |  |
| 2026-12-11 19:02:28 | Putupaula (Kalu Ganga) | 0.69 | 🟢 Normal | -0.010 |  |
| 2026-12-11 19:02:15 | Peradeniya (Mahaweli Ganga) | 3.46 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 19:02:12 | Glencourse (Kelani Ganga) | 9.76 | 🟢 Normal | -0.052 |  |
| 2026-12-11 19:02:12 | Ellagawa (Kalu Ganga) | 5.00 | 🟢 Normal | -0.015 |  |
| 2026-12-11 19:02:05 | Moraketiya (Walawe Ganga) | 1.09 | 🟢 Normal | -0.039 |  |
| 2026-12-11 19:01:54 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:01:31 | Kithulgala (Kelani Ganga) | 1.95 | 🟢 Normal | 0.287 | 🔺 Rising |
| 2026-12-11 19:01:24 | Kuda Oya (Kirindi Oya) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:00:36 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:00:31 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:00:13 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:00:09 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 18:00:40 | Thanthirimale (Malwathu Oya) | 7.07 | 🟠 Minor Flood | -0.021 |  |
| 2026-12-11 19:03:08 | Manampitiya (Mahaweli Ganga) | 3.65 | 🟡 Alert | -0.031 |  |
| 2026-12-11 19:01:31 | Kithulgala (Kelani Ganga) | 1.95 | 🟢 Normal | 0.287 | 🔺 Rising |
| 2026-12-11 19:05:05 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | 0.145 | 🔺 Rising |
| 2026-12-11 19:03:37 | Siyambalanduwa (Heda Oya) | 1.15 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 19:02:15 | Peradeniya (Mahaweli Ganga) | 3.46 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 19:00:09 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:26:13 | Moragaswewa (Deduru Oya) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:00:31 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:01:54 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:04:16 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:02:52 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:00:36 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:03:51 | Dunamale (Aththanagalu Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:06:20 | Thaldena (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:02:52 | Katharagama (Menik Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:10:01 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:06:45 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:03:12 | Thalgahagoda (Nilwala Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:01:24 | Kuda Oya (Kirindi Oya) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:28:42 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.27 | 🟢 Normal | 0.000 |  |
| 2026-12-11 19:28:22 | Magura (Kalu Ganga) | 1.45 | 🟢 Normal | -0.004 |  |
| 2026-12-11 19:05:45 | Rathnapura (Kalu Ganga) | 1.49 | 🟢 Normal | -0.009 |  |
| 2026-12-11 19:04:20 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-11 19:03:44 | Giriulla (Maha Oya) | 1.96 | 🟢 Normal | -0.010 |  |
| 2026-12-11 19:02:28 | Putupaula (Kalu Ganga) | 0.69 | 🟢 Normal | -0.010 |  |
| 2026-12-11 19:05:54 | Baddegama (Gin Ganga) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-11 19:02:51 | Thanamalwila (Kirindi Oya) | 1.11 | 🟢 Normal | -0.011 |  |
| 2026-12-11 19:03:08 | Padiyathalawa (Maduru Oya) | 1.24 | 🟢 Normal | -0.011 |  |
| 2026-12-11 19:11:42 | Panadugama (Nilwala Ganga) | 3.56 | 🟢 Normal | -0.012 |  |
| 2026-12-11 19:02:12 | Ellagawa (Kalu Ganga) | 5.00 | 🟢 Normal | -0.015 |  |
| 2026-12-11 19:06:10 | Hanwella (Kelani Ganga) | 1.64 | 🟢 Normal | -0.019 |  |
| 2026-12-11 19:03:16 | Badalgama (Maha Oya) | 3.15 | 🟢 Normal | -0.021 |  |
| 2026-12-11 19:03:17 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | -0.031 |  |
| 2026-12-11 19:03:32 | Horowpothana (Yan Oya) | 2.47 | 🟢 Normal | -0.032 |  |
| 2026-12-11 19:02:05 | Moraketiya (Walawe Ganga) | 1.09 | 🟢 Normal | -0.039 |  |
| 2026-12-11 18:01:42 | Weraganthota (Mahaweli Ganga) | -0.24 | 🟢 Normal | -0.049 |  |
| 2026-12-11 19:02:12 | Glencourse (Kelani Ganga) | 9.76 | 🟢 Normal | -0.052 |  |
| 2026-12-11 18:02:53 | Galgamuwa (Mee Oya) | 1.68 | 🟢 Normal | -0.054 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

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

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)