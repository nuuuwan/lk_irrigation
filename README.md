# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--12_15:12:33-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **340,596 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 15:12:33 | Rathnapura (Kalu Ganga) | 1.38 | 🟢 Normal | 0.087 | 🔺 Rising |
| 2026-12-12 15:11:59 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:09:06 | Urawa (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:07:41 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | -0.010 |  |
| 2026-12-12 15:06:33 | Panadugama (Nilwala Ganga) | 3.33 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:06:28 | Padiyathalawa (Maduru Oya) | 1.30 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-12 15:06:10 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:05:30 | Katharagama (Menik Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:05:22 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:05:11 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-12 15:05:09 | Nakkala (Kumbukkan Oya) | 1.65 | 🟢 Normal | -0.018 |  |
| 2026-12-12 15:05:02 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:04:59 | Urawa (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:04:59 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:04:50 | Horowpothana (Yan Oya) | 2.52 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:04:49 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:04:44 | Badalgama (Maha Oya) | 2.97 | 🟢 Normal | -0.010 |  |
| 2026-12-12 15:04:39 | Dunamale (Aththanagalu Oya) | 1.34 | 🟢 Normal | -0.039 |  |
| 2026-12-12 15:04:17 | Baddegama (Gin Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:04:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.25 | 🟢 Normal | -0.010 |  |
| 2026-12-12 15:03:52 | Thanthirimale (Malwathu Oya) | 6.20 | 🟡 Alert | -0.077 |  |
| 2026-12-12 15:03:52 | Thanamalwila (Kirindi Oya) | 0.98 | 🟢 Normal | -0.020 |  |
| 2026-12-12 15:03:40 | Moragaswewa (Deduru Oya) | 1.45 | 🟢 Normal | -0.019 |  |
| 2026-12-12 15:03:28 | Ellagawa (Kalu Ganga) | 4.83 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:03:10 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 15:03:07 | Magura (Kalu Ganga) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:03:04 | Weraganthota (Mahaweli Ganga) | -0.12 | 🟢 Normal | 0.128 | 🔺 Rising |
| 2026-12-12 15:02:54 | Hanwella (Kelani Ganga) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-12 15:02:46 | Glencourse (Kelani Ganga) | 9.81 | 🟢 Normal | -0.032 |  |
| 2026-12-12 15:02:43 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:02:14 | Siyambalanduwa (Heda Oya) | 1.92 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 15:02:07 | Wellawaya (Kirindi Oya) | 1.08 | 🟢 Normal | -0.010 |  |
| 2026-12-12 15:01:45 | Thaldena (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.080 |  |
| 2026-12-12 15:01:45 | Giriulla (Maha Oya) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:01:37 | Manampitiya (Mahaweli Ganga) | 3.19 | 🟡 Alert | -0.010 |  |
| 2026-12-12 15:01:25 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 15:01:18 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | -0.010 |  |
| 2026-12-12 15:01:08 | Peradeniya (Mahaweli Ganga) | 3.40 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:00:33 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | -0.082 |  |
| 2026-12-12 15:00:31 | Thalgahagoda (Nilwala Ganga) | 0.65 | 🟢 Normal | 0.021 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 15:01:37 | Manampitiya (Mahaweli Ganga) | 3.19 | 🟡 Alert | -0.010 |  |
| 2026-12-12 15:03:52 | Thanthirimale (Malwathu Oya) | 6.20 | 🟡 Alert | -0.077 |  |
| 2026-12-12 15:03:04 | Weraganthota (Mahaweli Ganga) | -0.12 | 🟢 Normal | 0.128 | 🔺 Rising |
| 2026-12-12 15:06:28 | Padiyathalawa (Maduru Oya) | 1.30 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-12 15:12:33 | Rathnapura (Kalu Ganga) | 1.38 | 🟢 Normal | 0.087 | 🔺 Rising |
| 2026-12-12 15:05:11 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-12 15:00:31 | Thalgahagoda (Nilwala Ganga) | 0.65 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-12 15:02:14 | Siyambalanduwa (Heda Oya) | 1.92 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 15:03:10 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 15:01:25 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 15:04:59 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:01:45 | Giriulla (Maha Oya) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:04:50 | Horowpothana (Yan Oya) | 2.52 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:04:49 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:03:07 | Magura (Kalu Ganga) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:11:59 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:05:22 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:03:28 | Ellagawa (Kalu Ganga) | 4.83 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:04:17 | Baddegama (Gin Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:06:33 | Panadugama (Nilwala Ganga) | 3.33 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:06:10 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:05:30 | Katharagama (Menik Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:02:43 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:01:08 | Peradeniya (Mahaweli Ganga) | 3.40 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:09:06 | Urawa (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:05:02 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 15:04:44 | Badalgama (Maha Oya) | 2.97 | 🟢 Normal | -0.010 |  |
| 2026-12-12 15:02:07 | Wellawaya (Kirindi Oya) | 1.08 | 🟢 Normal | -0.010 |  |
| 2026-12-12 15:04:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.25 | 🟢 Normal | -0.010 |  |
| 2026-12-12 15:07:41 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | -0.010 |  |
| 2026-12-12 15:01:18 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | -0.010 |  |
| 2026-12-12 15:02:54 | Hanwella (Kelani Ganga) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-12 15:05:09 | Nakkala (Kumbukkan Oya) | 1.65 | 🟢 Normal | -0.018 |  |
| 2026-12-12 15:03:40 | Moragaswewa (Deduru Oya) | 1.45 | 🟢 Normal | -0.019 |  |
| 2026-12-12 15:03:52 | Thanamalwila (Kirindi Oya) | 0.98 | 🟢 Normal | -0.020 |  |
| 2026-12-12 15:02:46 | Glencourse (Kelani Ganga) | 9.81 | 🟢 Normal | -0.032 |  |
| 2026-12-12 15:04:39 | Dunamale (Aththanagalu Oya) | 1.34 | 🟢 Normal | -0.039 |  |
| 2026-12-12 15:01:45 | Thaldena (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.080 |  |
| 2026-12-12 15:00:33 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | -0.082 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)