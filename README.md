# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_18:14:00-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,352 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Manampitiya — Alert; 🟡 Urawa — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 18:14:00 | Thanthirimale (Malwathu Oya) | 2.08 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:13:42 | Urawa (Nilwala Ganga) | 3.00 | 🟡 Alert | 0.000 |  |
| 2026-12-06 18:12:27 | Norwood (Kelani Ganga) | 1.04 | 🟢 Normal | -0.045 |  |
| 2026-12-06 18:11:48 | Padiyathalawa (Maduru Oya) | 3.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:10:53 | Holombuwa (Kelani Ganga) | 1.15 | 🟢 Normal | 0.283 | 🔺 Rising |
| 2026-12-06 18:05:39 | Katharagama (Menik Ganga) | -0.02 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 18:05:07 | Kithulgala (Kelani Ganga) | 1.89 | 🟢 Normal | -0.087 |  |
| 2026-12-06 18:05:02 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:05:02 | Glencourse (Kelani Ganga) | 9.75 | 🟢 Normal | -0.031 |  |
| 2026-12-06 18:04:53 | Rathnapura (Kalu Ganga) | 2.14 | 🟢 Normal | 0.254 | 🔺 Rising |
| 2026-12-06 18:04:49 | Deraniyagala (Kelani Ganga) | 1.39 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-06 18:04:44 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:04:15 | Thawalama (Gin Ganga) | 2.22 | 🟢 Normal | 0.121 | 🔺 Rising |
| 2026-12-06 18:04:07 | Thaldena (Mahaweli Ganga) | 1.37 | 🟢 Normal | 0.077 | 🔺 Rising |
| 2026-12-06 18:03:44 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:03:23 | Ellagawa (Kalu Ganga) | 5.24 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-06 18:03:18 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-12-06 18:03:17 | Nakkala (Kumbukkan Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:03:07 | Horowpothana (Yan Oya) | 5.81 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-06 18:03:04 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:03:01 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:03:01 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:02:32 | Giriulla (Maha Oya) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:02:23 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.38 | 🟢 Normal | -0.025 |  |
| 2026-12-06 18:02:20 | Badalgama (Maha Oya) | 3.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:02:15 | Magura (Kalu Ganga) | 2.03 | 🟢 Normal | -0.011 |  |
| 2026-12-06 18:02:04 | Urawa (Nilwala Ganga) | 3.00 | 🟡 Alert | 0.000 |  |
| 2026-12-06 18:02:04 | Manampitiya (Mahaweli Ganga) | 4.14 | 🟡 Alert | 0.032 | 🔺 Rising |
| 2026-12-06 18:02:00 | Weraganthota (Mahaweli Ganga) | 1.65 | 🟢 Normal | 0.921 | 🔺 Rising |
| 2026-12-06 18:01:57 | Panadugama (Nilwala Ganga) | 5.32 | 🟡 Alert | 0.384 | 🔺 Rising |
| 2026-12-06 18:01:32 | Nawalapitiya (Mahaweli Ganga) | 1.85 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-06 18:01:31 | Moragaswewa (Deduru Oya) | 4.20 | 🟢 Normal | -0.060 |  |
| 2026-12-06 18:01:20 | Peradeniya (Mahaweli Ganga) | 4.45 | 🟢 Normal | -0.110 |  |
| 2026-12-06 18:01:20 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:01:15 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:01:05 | Siyambalanduwa (Heda Oya) | 1.91 | 🟢 Normal | 0.545 | 🔺 Rising |
| 2026-12-06 18:01:00 | Putupaula (Kalu Ganga) | 0.83 | 🟢 Normal | -0.072 |  |
| 2026-12-06 18:00:28 | Pitabeddara (Nilwala Ganga) | 3.10 | 🟢 Normal | 0.411 | 🔺 Rising |
| 2026-12-06 18:00:13 | Baddegama (Gin Ganga) | 2.08 | 🟢 Normal | -0.022 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 18:01:57 | Panadugama (Nilwala Ganga) | 5.32 | 🟡 Alert | 0.384 | 🔺 Rising |
| 2026-12-06 18:02:04 | Manampitiya (Mahaweli Ganga) | 4.14 | 🟡 Alert | 0.032 | 🔺 Rising |
| 2026-12-06 18:13:42 | Urawa (Nilwala Ganga) | 3.00 | 🟡 Alert | 0.000 |  |
| 2026-12-06 18:03:18 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-12-06 18:02:00 | Weraganthota (Mahaweli Ganga) | 1.65 | 🟢 Normal | 0.921 | 🔺 Rising |
| 2026-12-06 18:01:05 | Siyambalanduwa (Heda Oya) | 1.91 | 🟢 Normal | 0.545 | 🔺 Rising |
| 2026-12-06 18:00:28 | Pitabeddara (Nilwala Ganga) | 3.10 | 🟢 Normal | 0.411 | 🔺 Rising |
| 2026-12-06 18:10:53 | Holombuwa (Kelani Ganga) | 1.15 | 🟢 Normal | 0.283 | 🔺 Rising |
| 2026-12-06 18:04:53 | Rathnapura (Kalu Ganga) | 2.14 | 🟢 Normal | 0.254 | 🔺 Rising |
| 2026-12-06 18:04:15 | Thawalama (Gin Ganga) | 2.22 | 🟢 Normal | 0.121 | 🔺 Rising |
| 2026-12-06 18:03:23 | Ellagawa (Kalu Ganga) | 5.24 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-06 18:04:07 | Thaldena (Mahaweli Ganga) | 1.37 | 🟢 Normal | 0.077 | 🔺 Rising |
| 2026-12-06 18:03:07 | Horowpothana (Yan Oya) | 5.81 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-06 18:04:49 | Deraniyagala (Kelani Ganga) | 1.39 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-06 18:01:32 | Nawalapitiya (Mahaweli Ganga) | 1.85 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-06 18:05:39 | Katharagama (Menik Ganga) | -0.02 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 18:05:02 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:03:17 | Nakkala (Kumbukkan Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:01:20 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:02:32 | Giriulla (Maha Oya) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:03:04 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:11:48 | Padiyathalawa (Maduru Oya) | 3.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:03:01 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:04:44 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:03:44 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:02:20 | Badalgama (Maha Oya) | 3.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:14:00 | Thanthirimale (Malwathu Oya) | 2.08 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:01:15 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:03:01 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:02:15 | Magura (Kalu Ganga) | 2.03 | 🟢 Normal | -0.011 |  |
| 2026-12-06 17:08:27 | Galgamuwa (Mee Oya) | 0.73 | 🟢 Normal | -0.018 |  |
| 2026-12-06 18:00:13 | Baddegama (Gin Ganga) | 2.08 | 🟢 Normal | -0.022 |  |
| 2026-12-06 18:02:23 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.38 | 🟢 Normal | -0.025 |  |
| 2026-12-06 18:05:02 | Glencourse (Kelani Ganga) | 9.75 | 🟢 Normal | -0.031 |  |
| 2026-12-06 18:12:27 | Norwood (Kelani Ganga) | 1.04 | 🟢 Normal | -0.045 |  |
| 2026-12-06 18:01:31 | Moragaswewa (Deduru Oya) | 4.20 | 🟢 Normal | -0.060 |  |
| 2026-12-06 18:01:00 | Putupaula (Kalu Ganga) | 0.83 | 🟢 Normal | -0.072 |  |
| 2026-12-06 18:05:07 | Kithulgala (Kelani Ganga) | 1.89 | 🟢 Normal | -0.087 |  |
| 2026-12-06 18:01:20 | Peradeniya (Mahaweli Ganga) | 4.45 | 🟢 Normal | -0.110 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)