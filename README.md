# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_19:32:58-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,388 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Urawa — Alert; 🟡 Manampitiya — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 19:32:58 | Thawalama (Gin Ganga) | 2.37 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-06 19:14:44 | Magura (Kalu Ganga) | 2.05 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-06 19:11:05 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.36 | 🟢 Normal | -0.017 |  |
| 2026-12-06 19:10:23 | Baddegama (Gin Ganga) | 2.18 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-06 19:10:10 | Thaldena (Mahaweli Ganga) | 1.48 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-06 19:09:40 | Katharagama (Menik Ganga) | -0.01 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-06 19:09:14 | Moragaswewa (Deduru Oya) | 4.14 | 🟢 Normal | -0.053 |  |
| 2026-12-06 19:08:34 | Norwood (Kelani Ganga) | 1.02 | 🟢 Normal | -0.021 |  |
| 2026-12-06 19:06:43 | Manampitiya (Mahaweli Ganga) | 4.17 | 🟡 Alert | 0.028 | 🔺 Rising |
| 2026-12-06 19:06:35 | Badalgama (Maha Oya) | 3.04 | 🟢 Normal | -0.009 |  |
| 2026-12-06 19:06:21 | Padiyathalawa (Maduru Oya) | 3.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 19:05:55 | Hanwella (Kelani Ganga) | 1.61 | 🟢 Normal | -0.010 |  |
| 2026-12-06 19:05:38 | Urawa (Nilwala Ganga) | 3.06 | 🟡 Alert | 0.069 | 🔺 Rising |
| 2026-12-06 19:05:23 | Rathnapura (Kalu Ganga) | 2.33 | 🟢 Normal | 0.188 | 🔺 Rising |
| 2026-12-06 19:04:28 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | -0.028 |  |
| 2026-12-06 19:04:10 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-06 19:04:01 | Glencourse (Kelani Ganga) | 9.85 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-06 19:03:46 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 19:03:46 | Ellagawa (Kalu Ganga) | 5.35 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-06 19:03:44 | Peradeniya (Mahaweli Ganga) | 4.24 | 🟢 Normal | -0.202 |  |
| 2026-12-06 19:03:11 | Dunamale (Aththanagalu Oya) | 1.96 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-06 19:03:10 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-06 19:03:10 | Siyambalanduwa (Heda Oya) | 2.15 | 🟢 Normal | 0.232 | 🔺 Rising |
| 2026-12-06 19:02:57 | Pitabeddara (Nilwala Ganga) | 3.30 | 🟢 Normal | 0.192 | 🔺 Rising |
| 2026-12-06 19:02:47 | Panadugama (Nilwala Ganga) | 5.62 | 🟡 Alert | 0.296 | 🔺 Rising |
| 2026-12-06 19:02:47 | Nawalapitiya (Mahaweli Ganga) | 1.80 | 🟢 Normal | -0.049 |  |
| 2026-12-06 19:02:41 | Horowpothana (Yan Oya) | 5.84 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-06 19:02:40 | Kithulgala (Kelani Ganga) | 1.90 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 19:02:38 | Thalgahagoda (Nilwala Ganga) | 1.46 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-06 19:02:23 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-06 19:02:15 | Giriulla (Maha Oya) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-06 19:02:08 | Deraniyagala (Kelani Ganga) | 1.49 | 🟢 Normal | 0.105 | 🔺 Rising |
| 2026-12-06 19:01:42 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 19:01:39 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-06 19:01:07 | Holombuwa (Kelani Ganga) | 1.66 | 🟢 Normal | 0.609 | 🔺 Rising |
| 2026-12-06 19:00:28 | Nakkala (Kumbukkan Oya) | 1.48 | 🟢 Normal | 0.010 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 19:02:47 | Panadugama (Nilwala Ganga) | 5.62 | 🟡 Alert | 0.296 | 🔺 Rising |
| 2026-12-06 19:05:38 | Urawa (Nilwala Ganga) | 3.06 | 🟡 Alert | 0.069 | 🔺 Rising |
| 2026-12-06 19:06:43 | Manampitiya (Mahaweli Ganga) | 4.17 | 🟡 Alert | 0.028 | 🔺 Rising |
| 2026-12-06 19:02:38 | Thalgahagoda (Nilwala Ganga) | 1.46 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-06 18:02:00 | Weraganthota (Mahaweli Ganga) | 1.65 | 🟢 Normal | 0.921 | 🔺 Rising |
| 2026-12-06 19:01:07 | Holombuwa (Kelani Ganga) | 1.66 | 🟢 Normal | 0.609 | 🔺 Rising |
| 2026-12-06 19:03:10 | Siyambalanduwa (Heda Oya) | 2.15 | 🟢 Normal | 0.232 | 🔺 Rising |
| 2026-12-06 19:02:57 | Pitabeddara (Nilwala Ganga) | 3.30 | 🟢 Normal | 0.192 | 🔺 Rising |
| 2026-12-06 19:05:23 | Rathnapura (Kalu Ganga) | 2.33 | 🟢 Normal | 0.188 | 🔺 Rising |
| 2026-12-06 19:03:46 | Ellagawa (Kalu Ganga) | 5.35 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-06 19:02:08 | Deraniyagala (Kelani Ganga) | 1.49 | 🟢 Normal | 0.105 | 🔺 Rising |
| 2026-12-06 19:04:01 | Glencourse (Kelani Ganga) | 9.85 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-06 19:32:58 | Thawalama (Gin Ganga) | 2.37 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-06 19:10:10 | Thaldena (Mahaweli Ganga) | 1.48 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-06 19:10:23 | Baddegama (Gin Ganga) | 2.18 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-06 19:03:11 | Dunamale (Aththanagalu Oya) | 1.96 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-06 19:02:41 | Horowpothana (Yan Oya) | 5.84 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-06 19:04:10 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-06 19:03:10 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-06 19:14:44 | Magura (Kalu Ganga) | 2.05 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-06 19:00:28 | Nakkala (Kumbukkan Oya) | 1.48 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 19:02:40 | Kithulgala (Kelani Ganga) | 1.90 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 19:03:46 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 19:09:40 | Katharagama (Menik Ganga) | -0.01 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-06 19:01:42 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 19:02:15 | Giriulla (Maha Oya) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-06 19:06:21 | Padiyathalawa (Maduru Oya) | 3.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 19:02:23 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:14:00 | Thanthirimale (Malwathu Oya) | 2.08 | 🟢 Normal | 0.000 |  |
| 2026-12-06 19:01:39 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-06 19:06:35 | Badalgama (Maha Oya) | 3.04 | 🟢 Normal | -0.009 |  |
| 2026-12-06 19:05:55 | Hanwella (Kelani Ganga) | 1.61 | 🟢 Normal | -0.010 |  |
| 2026-12-06 19:11:05 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.36 | 🟢 Normal | -0.017 |  |
| 2026-12-06 17:08:27 | Galgamuwa (Mee Oya) | 0.73 | 🟢 Normal | -0.018 |  |
| 2026-12-06 19:08:34 | Norwood (Kelani Ganga) | 1.02 | 🟢 Normal | -0.021 |  |
| 2026-12-06 19:04:28 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | -0.028 |  |
| 2026-12-06 19:02:47 | Nawalapitiya (Mahaweli Ganga) | 1.80 | 🟢 Normal | -0.049 |  |
| 2026-12-06 19:09:14 | Moragaswewa (Deduru Oya) | 4.14 | 🟢 Normal | -0.053 |  |
| 2026-12-06 19:03:44 | Peradeniya (Mahaweli Ganga) | 4.24 | 🟢 Normal | -0.202 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)