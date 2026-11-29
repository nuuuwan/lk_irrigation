# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_11:13:48-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **328,810 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Dunamale — Alert; 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 11:13:48 | Magura (Kalu Ganga) | 2.97 | 🟢 Normal | -0.052 |  |
| 2026-11-29 11:13:39 | Nakkala (Kumbukkan Oya) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:13:03 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:07:49 | Baddegama (Gin Ganga) | 2.70 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-11-29 11:07:35 | Panadugama (Nilwala Ganga) | 5.27 | 🟡 Alert | -0.049 |  |
| 2026-11-29 11:07:12 | Putupaula (Kalu Ganga) | 1.43 | 🟢 Normal | -0.019 |  |
| 2026-11-29 11:06:24 | Urawa (Nilwala Ganga) | 1.04 | 🟢 Normal | -0.012 |  |
| 2026-11-29 11:06:24 | Holombuwa (Kelani Ganga) | 0.92 | 🟢 Normal | -0.028 |  |
| 2026-11-29 11:06:20 | Pitabeddara (Nilwala Ganga) | 1.55 | 🟢 Normal | -0.050 |  |
| 2026-11-29 11:05:52 | Peradeniya (Mahaweli Ganga) | 2.55 | 🟢 Normal | -0.051 |  |
| 2026-11-29 11:05:43 | Glencourse (Kelani Ganga) | 10.63 | 🟢 Normal | -0.062 |  |
| 2026-11-29 11:05:13 | Katharagama (Menik Ganga) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:04:52 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-11-29 11:04:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.88 | 🟢 Normal | -0.019 |  |
| 2026-11-29 11:04:16 | Badalgama (Maha Oya) | 3.13 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:03:50 | Padiyathalawa (Maduru Oya) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:03:49 | Thalgahagoda (Nilwala Ganga) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:03:44 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:03:37 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:03:29 | Rathnapura (Kalu Ganga) | 3.44 | 🟢 Normal | -0.201 |  |
| 2026-11-29 11:03:08 | Galgamuwa (Mee Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:02:51 | Hanwella (Kelani Ganga) | 2.85 | 🟢 Normal | -0.070 |  |
| 2026-11-29 11:02:48 | Kithulgala (Kelani Ganga) | 1.47 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-11-29 11:02:48 | Thawalama (Gin Ganga) | 2.15 | 🟢 Normal | -0.053 |  |
| 2026-11-29 11:02:40 | Galgamuwa (Mee Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:02:25 | Moraketiya (Walawe Ganga) | 3.10 | 🟡 Alert | -0.671 |  |
| 2026-11-29 11:02:23 | Giriulla (Maha Oya) | 1.88 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:02:18 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:02:16 | Dunamale (Aththanagalu Oya) | 3.33 | 🟡 Alert | -0.053 |  |
| 2026-11-29 11:02:11 | Thaldena (Mahaweli Ganga) | 0.55 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:02:10 | Kuda Oya (Kirindi Oya) | 1.97 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:02:08 | Siyambalanduwa (Heda Oya) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:01:44 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:01:30 | Thanamalwila (Kirindi Oya) | 1.70 | 🟢 Normal | -0.020 |  |
| 2026-11-29 11:01:26 | Manampitiya (Mahaweli Ganga) | 1.85 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-11-29 11:01:21 | Moragaswewa (Deduru Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:00:56 | Ellagawa (Kalu Ganga) | 6.92 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-11-29 11:00:48 | Weraganthota (Mahaweli Ganga) | -1.92 | 🟢 Normal | -0.060 |  |
| 2026-11-29 11:00:41 | Horowpothana (Yan Oya) | 2.18 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:00:17 | Wellawaya (Kirindi Oya) | 1.41 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 11:07:35 | Panadugama (Nilwala Ganga) | 5.27 | 🟡 Alert | -0.049 |  |
| 2026-11-29 11:02:16 | Dunamale (Aththanagalu Oya) | 3.33 | 🟡 Alert | -0.053 |  |
| 2026-11-29 11:02:25 | Moraketiya (Walawe Ganga) | 3.10 | 🟡 Alert | -0.671 |  |
| 2026-11-29 11:02:48 | Kithulgala (Kelani Ganga) | 1.47 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-11-29 11:01:26 | Manampitiya (Mahaweli Ganga) | 1.85 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-11-29 11:04:52 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-11-29 11:00:56 | Ellagawa (Kalu Ganga) | 6.92 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-11-29 11:07:49 | Baddegama (Gin Ganga) | 2.70 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-11-29 11:13:39 | Nakkala (Kumbukkan Oya) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:01:44 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:13:03 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:03:08 | Galgamuwa (Mee Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:03:37 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:03:50 | Padiyathalawa (Maduru Oya) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:05:13 | Katharagama (Menik Ganga) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:03:49 | Thalgahagoda (Nilwala Ganga) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-11-29 09:03:51 | Thanthirimale (Malwathu Oya) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:03:44 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:02:08 | Siyambalanduwa (Heda Oya) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:02:10 | Kuda Oya (Kirindi Oya) | 1.97 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:01:21 | Moragaswewa (Deduru Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:04:16 | Badalgama (Maha Oya) | 3.13 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:02:23 | Giriulla (Maha Oya) | 1.88 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:00:41 | Horowpothana (Yan Oya) | 2.18 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:02:11 | Thaldena (Mahaweli Ganga) | 0.55 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:06:24 | Urawa (Nilwala Ganga) | 1.04 | 🟢 Normal | -0.012 |  |
| 2026-11-29 11:04:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.88 | 🟢 Normal | -0.019 |  |
| 2026-11-29 11:07:12 | Putupaula (Kalu Ganga) | 1.43 | 🟢 Normal | -0.019 |  |
| 2026-11-29 11:01:30 | Thanamalwila (Kirindi Oya) | 1.70 | 🟢 Normal | -0.020 |  |
| 2026-11-29 11:00:17 | Wellawaya (Kirindi Oya) | 1.41 | 🟢 Normal | -0.020 |  |
| 2026-11-29 11:06:24 | Holombuwa (Kelani Ganga) | 0.92 | 🟢 Normal | -0.028 |  |
| 2026-11-29 11:06:20 | Pitabeddara (Nilwala Ganga) | 1.55 | 🟢 Normal | -0.050 |  |
| 2026-11-29 11:05:52 | Peradeniya (Mahaweli Ganga) | 2.55 | 🟢 Normal | -0.051 |  |
| 2026-11-29 11:13:48 | Magura (Kalu Ganga) | 2.97 | 🟢 Normal | -0.052 |  |
| 2026-11-29 11:02:48 | Thawalama (Gin Ganga) | 2.15 | 🟢 Normal | -0.053 |  |
| 2026-11-29 11:00:48 | Weraganthota (Mahaweli Ganga) | -1.92 | 🟢 Normal | -0.060 |  |
| 2026-11-29 11:05:43 | Glencourse (Kelani Ganga) | 10.63 | 🟢 Normal | -0.062 |  |
| 2026-11-29 11:02:51 | Hanwella (Kelani Ganga) | 2.85 | 🟢 Normal | -0.070 |  |
| 2026-11-29 11:03:29 | Rathnapura (Kalu Ganga) | 3.44 | 🟢 Normal | -0.201 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)