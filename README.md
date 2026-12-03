# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_21:18:55-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,774 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thawalama — Alert; 🟡 Magura — Alert; 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 21:18:55 | Rathnapura (Kalu Ganga) | 2.15 | 🟢 Normal | 0.139 | 🔺 Rising |
| 2026-12-03 21:08:11 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-03 21:08:06 | Magura (Kalu Ganga) | 4.15 | 🟡 Alert | 0.423 | 🔺 Rising |
| 2026-12-03 21:07:32 | Badalgama (Maha Oya) | 3.31 | 🟢 Normal | -0.019 |  |
| 2026-12-03 21:07:25 | Baddegama (Gin Ganga) | 2.47 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-03 21:07:16 | Hanwella (Kelani Ganga) | 2.85 | 🟢 Normal | 0.190 | 🔺 Rising |
| 2026-12-03 21:06:35 | Giriulla (Maha Oya) | 2.15 | 🟢 Normal | -0.021 |  |
| 2026-12-03 21:06:03 | Thanamalwila (Kirindi Oya) | 1.36 | 🟢 Normal | -0.010 |  |
| 2026-12-03 21:05:59 | Thaldena (Mahaweli Ganga) | 0.87 | 🟢 Normal | 0.127 | 🔺 Rising |
| 2026-12-03 21:05:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.94 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-03 21:05:28 | Urawa (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-03 21:05:28 | Peradeniya (Mahaweli Ganga) | 2.76 | 🟢 Normal | 0.000 |  |
| 2026-12-03 21:05:28 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-03 21:04:35 | Kuda Oya (Kirindi Oya) | 1.65 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 21:03:54 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-03 21:03:51 | Deraniyagala (Kelani Ganga) | 0.90 | 🟢 Normal | 0.303 | 🔺 Rising |
| 2026-12-03 21:03:39 | Thawalama (Gin Ganga) | 4.80 | 🟡 Alert | 0.686 | 🔺 Rising |
| 2026-12-03 21:03:30 | Katharagama (Menik Ganga) | 0.01 | 🟢 Normal | 0.000 |  |
| 2026-12-03 21:03:22 | Pitabeddara (Nilwala Ganga) | 2.10 | 🟢 Normal | -0.020 |  |
| 2026-12-03 21:03:16 | Panadugama (Nilwala Ganga) | 5.42 | 🟡 Alert | 0.012 | 🔺 Rising |
| 2026-12-03 21:03:14 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-03 21:03:13 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.022 | 🔺 Rising |
| 2026-12-03 21:03:11 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | -0.050 |  |
| 2026-12-03 21:03:07 | Ellagawa (Kalu Ganga) | 5.81 | 🟢 Normal | -0.048 |  |
| 2026-12-03 21:03:04 | Horowpothana (Yan Oya) | 4.12 | 🟢 Normal | -0.063 |  |
| 2026-12-03 21:03:03 | Dunamale (Aththanagalu Oya) | 3.20 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-03 21:02:53 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-03 21:02:51 | Manampitiya (Mahaweli Ganga) | 1.97 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-03 21:02:29 | Glencourse (Kelani Ganga) | 11.28 | 🟢 Normal | -0.102 |  |
| 2026-12-03 21:02:07 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-03 21:01:33 | Moraketiya (Walawe Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-03 21:01:31 | Nakkala (Kumbukkan Oya) | 2.67 | 🟢 Normal | 0.653 | 🔺 Rising |
| 2026-12-03 21:01:26 | Yaka Wewa (Ma Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-03 21:01:12 | Putupaula (Kalu Ganga) | 1.21 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-03 21:01:00 | Siyambalanduwa (Heda Oya) | 1.67 | 🟢 Normal | 0.065 | 🔺 Rising |
| 2026-12-03 21:00:39 | Moragaswewa (Deduru Oya) | 0.76 | 🟢 Normal | 0.278 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 21:03:39 | Thawalama (Gin Ganga) | 4.80 | 🟡 Alert | 0.686 | 🔺 Rising |
| 2026-12-03 21:08:06 | Magura (Kalu Ganga) | 4.15 | 🟡 Alert | 0.423 | 🔺 Rising |
| 2026-12-03 21:03:13 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.022 | 🔺 Rising |
| 2026-12-03 21:03:16 | Panadugama (Nilwala Ganga) | 5.42 | 🟡 Alert | 0.012 | 🔺 Rising |
| 2026-12-03 21:01:31 | Nakkala (Kumbukkan Oya) | 2.67 | 🟢 Normal | 0.653 | 🔺 Rising |
| 2026-12-03 21:03:51 | Deraniyagala (Kelani Ganga) | 0.90 | 🟢 Normal | 0.303 | 🔺 Rising |
| 2026-12-03 21:00:39 | Moragaswewa (Deduru Oya) | 0.76 | 🟢 Normal | 0.278 | 🔺 Rising |
| 2026-12-03 21:07:16 | Hanwella (Kelani Ganga) | 2.85 | 🟢 Normal | 0.190 | 🔺 Rising |
| 2026-12-03 21:18:55 | Rathnapura (Kalu Ganga) | 2.15 | 🟢 Normal | 0.139 | 🔺 Rising |
| 2026-12-03 21:05:59 | Thaldena (Mahaweli Ganga) | 0.87 | 🟢 Normal | 0.127 | 🔺 Rising |
| 2026-12-03 21:02:07 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-03 21:05:28 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-03 21:01:00 | Siyambalanduwa (Heda Oya) | 1.67 | 🟢 Normal | 0.065 | 🔺 Rising |
| 2026-12-03 21:05:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.94 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-03 21:03:03 | Dunamale (Aththanagalu Oya) | 3.20 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-03 21:03:54 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-03 21:07:25 | Baddegama (Gin Ganga) | 2.47 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-03 18:00:08 | Weraganthota (Mahaweli Ganga) | -1.58 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-03 21:01:12 | Putupaula (Kalu Ganga) | 1.21 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-03 21:05:28 | Urawa (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-03 21:02:51 | Manampitiya (Mahaweli Ganga) | 1.97 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-03 21:04:35 | Kuda Oya (Kirindi Oya) | 1.65 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 21:02:53 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-03 21:01:26 | Yaka Wewa (Ma Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:04:44 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-03 21:03:14 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-03 21:01:33 | Moraketiya (Walawe Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-03 21:03:30 | Katharagama (Menik Ganga) | 0.01 | 🟢 Normal | 0.000 |  |
| 2026-12-03 21:08:11 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-03 21:05:28 | Peradeniya (Mahaweli Ganga) | 2.76 | 🟢 Normal | 0.000 |  |
| 2026-12-03 21:06:03 | Thanamalwila (Kirindi Oya) | 1.36 | 🟢 Normal | -0.010 |  |
| 2026-12-03 21:07:32 | Badalgama (Maha Oya) | 3.31 | 🟢 Normal | -0.019 |  |
| 2026-12-03 21:03:22 | Pitabeddara (Nilwala Ganga) | 2.10 | 🟢 Normal | -0.020 |  |
| 2026-12-03 21:06:35 | Giriulla (Maha Oya) | 2.15 | 🟢 Normal | -0.021 |  |
| 2026-12-03 21:03:07 | Ellagawa (Kalu Ganga) | 5.81 | 🟢 Normal | -0.048 |  |
| 2026-12-03 21:03:11 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | -0.050 |  |
| 2026-12-03 21:03:04 | Horowpothana (Yan Oya) | 4.12 | 🟢 Normal | -0.063 |  |
| 2026-12-03 21:02:29 | Glencourse (Kelani Ganga) | 11.28 | 🟢 Normal | -0.102 |  |
| 2026-12-03 18:03:03 | Thanthirimale (Malwathu Oya) | 2.32 | 🟢 Normal | -0.142 |  |

## River Water Level Charts by Station

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)