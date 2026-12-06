# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_17:15:28-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,313 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 17:15:28 | Horowpothana (Yan Oya) | 5.77 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-06 17:13:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.40 | 🟢 Normal | -0.019 |  |
| 2026-12-06 17:09:03 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-06 17:08:27 | Galgamuwa (Mee Oya) | 0.73 | 🟢 Normal | -0.018 |  |
| 2026-12-06 17:08:02 | Magura (Kalu Ganga) | 2.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 17:07:27 | Glencourse (Kelani Ganga) | 9.78 | 🟢 Normal | -0.058 |  |
| 2026-12-06 17:06:54 | Peradeniya (Mahaweli Ganga) | 4.55 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 17:06:45 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-06 17:06:38 | Baddegama (Gin Ganga) | 2.10 | 🟢 Normal | -0.012 |  |
| 2026-12-06 17:06:37 | Weraganthota (Mahaweli Ganga) | 0.80 | 🟢 Normal | 0.149 | 🔺 Rising |
| 2026-12-06 17:06:15 | Manampitiya (Mahaweli Ganga) | 4.11 | 🟡 Alert | 0.000 |  |
| 2026-12-06 17:05:38 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | -0.010 |  |
| 2026-12-06 17:05:29 | Badalgama (Maha Oya) | 3.05 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-06 17:05:20 | Padiyathalawa (Maduru Oya) | 3.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 17:05:17 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 17:05:13 | Norwood (Kelani Ganga) | 1.09 | 🟢 Normal | -0.054 |  |
| 2026-12-06 17:05:09 | Holombuwa (Kelani Ganga) | 0.84 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-06 17:04:44 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-06 17:04:42 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-06 17:04:35 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-06 17:04:32 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 17:04:25 | Ellagawa (Kalu Ganga) | 5.15 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-06 17:04:05 | Panadugama (Nilwala Ganga) | 4.95 | 🟢 Normal | 0.383 | 🔺 Rising |
| 2026-12-06 17:04:04 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | -0.010 |  |
| 2026-12-06 17:03:30 | Rathnapura (Kalu Ganga) | 1.88 | 🟢 Normal | 0.123 | 🔺 Rising |
| 2026-12-06 17:03:24 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.063 |  |
| 2026-12-06 17:03:16 | Giriulla (Maha Oya) | 1.85 | 🟢 Normal | -0.010 |  |
| 2026-12-06 17:02:50 | Nakkala (Kumbukkan Oya) | 1.47 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 17:02:50 | Kithulgala (Kelani Ganga) | 1.98 | 🟢 Normal | 0.473 | 🔺 Rising |
| 2026-12-06 17:02:42 | Siyambalanduwa (Heda Oya) | 1.38 | 🟢 Normal | 0.346 | 🔺 Rising |
| 2026-12-06 17:02:34 | Putupaula (Kalu Ganga) | 0.90 | 🟢 Normal | -0.086 |  |
| 2026-12-06 17:02:30 | Deraniyagala (Kelani Ganga) | 1.34 | 🟢 Normal | 0.427 | 🔺 Rising |
| 2026-12-06 17:02:08 | Thaldena (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-06 17:02:02 | Pitabeddara (Nilwala Ganga) | 2.70 | 🟢 Normal | 0.322 | 🔺 Rising |
| 2026-12-06 17:01:53 | Moragaswewa (Deduru Oya) | 4.26 | 🟢 Normal | -0.120 |  |
| 2026-12-06 17:01:38 | Thanthirimale (Malwathu Oya) | 2.08 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 17:01:33 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 17:01:14 | Nawalapitiya (Mahaweli Ganga) | 1.81 | 🟢 Normal | 0.204 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 17:06:15 | Manampitiya (Mahaweli Ganga) | 4.11 | 🟡 Alert | 0.000 |  |
| 2026-12-06 17:05:38 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | -0.010 |  |
| 2026-12-06 16:03:11 | Urawa (Nilwala Ganga) | 2.20 | 🟢 Normal | 1.253 | 🔺 Rising |
| 2026-12-06 17:02:50 | Kithulgala (Kelani Ganga) | 1.98 | 🟢 Normal | 0.473 | 🔺 Rising |
| 2026-12-06 17:02:30 | Deraniyagala (Kelani Ganga) | 1.34 | 🟢 Normal | 0.427 | 🔺 Rising |
| 2026-12-06 17:04:05 | Panadugama (Nilwala Ganga) | 4.95 | 🟢 Normal | 0.383 | 🔺 Rising |
| 2026-12-06 17:02:42 | Siyambalanduwa (Heda Oya) | 1.38 | 🟢 Normal | 0.346 | 🔺 Rising |
| 2026-12-06 17:02:02 | Pitabeddara (Nilwala Ganga) | 2.70 | 🟢 Normal | 0.322 | 🔺 Rising |
| 2026-12-06 17:01:14 | Nawalapitiya (Mahaweli Ganga) | 1.81 | 🟢 Normal | 0.204 | 🔺 Rising |
| 2026-12-06 17:06:37 | Weraganthota (Mahaweli Ganga) | 0.80 | 🟢 Normal | 0.149 | 🔺 Rising |
| 2026-12-06 17:04:35 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-06 17:03:30 | Rathnapura (Kalu Ganga) | 1.88 | 🟢 Normal | 0.123 | 🔺 Rising |
| 2026-12-06 17:02:08 | Thaldena (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-06 17:09:03 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-06 17:05:09 | Holombuwa (Kelani Ganga) | 0.84 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-06 17:04:25 | Ellagawa (Kalu Ganga) | 5.15 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-06 17:15:28 | Horowpothana (Yan Oya) | 5.77 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-06 17:06:54 | Peradeniya (Mahaweli Ganga) | 4.55 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 17:02:50 | Nakkala (Kumbukkan Oya) | 1.47 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 17:01:38 | Thanthirimale (Malwathu Oya) | 2.08 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 17:05:29 | Badalgama (Maha Oya) | 3.05 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-06 17:04:32 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 17:01:33 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 17:08:02 | Magura (Kalu Ganga) | 2.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 17:05:20 | Padiyathalawa (Maduru Oya) | 3.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 17:06:45 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-06 17:05:17 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 17:04:44 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-06 17:04:42 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-06 17:04:04 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | -0.010 |  |
| 2026-12-06 17:03:16 | Giriulla (Maha Oya) | 1.85 | 🟢 Normal | -0.010 |  |
| 2026-12-06 17:06:38 | Baddegama (Gin Ganga) | 2.10 | 🟢 Normal | -0.012 |  |
| 2026-12-06 17:08:27 | Galgamuwa (Mee Oya) | 0.73 | 🟢 Normal | -0.018 |  |
| 2026-12-06 17:13:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.40 | 🟢 Normal | -0.019 |  |
| 2026-12-06 17:05:13 | Norwood (Kelani Ganga) | 1.09 | 🟢 Normal | -0.054 |  |
| 2026-12-06 17:07:27 | Glencourse (Kelani Ganga) | 9.78 | 🟢 Normal | -0.058 |  |
| 2026-12-06 17:03:24 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.063 |  |
| 2026-12-06 17:02:34 | Putupaula (Kalu Ganga) | 0.90 | 🟢 Normal | -0.086 |  |
| 2026-12-06 17:01:53 | Moragaswewa (Deduru Oya) | 4.26 | 🟢 Normal | -0.120 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)