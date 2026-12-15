# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--16_02:24:39-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,691 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **32** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 02:24:39 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-16 02:17:19 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:14:47 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:10:27 | Rathnapura (Kalu Ganga) | 2.62 | 🟢 Normal | -0.044 |  |
| 2026-12-16 02:07:27 | Giriulla (Maha Oya) | 2.17 | 🟢 Normal | -0.009 |  |
| 2026-12-16 02:07:26 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.47 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-16 02:07:11 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:06:20 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:06:17 | Magura (Kalu Ganga) | 1.92 | 🟢 Normal | -0.011 |  |
| 2026-12-16 02:05:52 | Hanwella (Kelani Ganga) | 3.08 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-16 02:05:41 | Urawa (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:05:13 | Thawalama (Gin Ganga) | 2.64 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-16 02:05:00 | Badalgama (Maha Oya) | 3.31 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:04:43 | Deraniyagala (Kelani Ganga) | 1.12 | 🟢 Normal | -0.106 |  |
| 2026-12-16 02:03:54 | Urawa (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:03:40 | Thaldena (Mahaweli Ganga) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-12-16 02:03:40 | Padiyathalawa (Maduru Oya) | 1.20 | 🟢 Normal | -0.052 |  |
| 2026-12-16 02:02:50 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:02:35 | Dunamale (Aththanagalu Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:02:33 | Siyambalanduwa (Heda Oya) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-16 02:02:21 | Katharagama (Menik Ganga) | -0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:02:19 | Manampitiya (Mahaweli Ganga) | 3.13 | 🟡 Alert | -0.021 |  |
| 2026-12-16 02:02:16 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | -0.011 |  |
| 2026-12-16 02:02:11 | Panadugama (Nilwala Ganga) | 4.32 | 🟢 Normal | -0.027 |  |
| 2026-12-16 02:02:07 | Ellagawa (Kalu Ganga) | 7.11 | 🟢 Normal | -0.097 |  |
| 2026-12-16 02:02:02 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-16 02:02:01 | Moraketiya (Walawe Ganga) | 3.10 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-16 02:01:43 | Peradeniya (Mahaweli Ganga) | 3.34 | 🟢 Normal | -0.020 |  |
| 2026-12-16 02:01:34 | Moragaswewa (Deduru Oya) | 3.13 | 🟢 Normal | -0.050 |  |
| 2026-12-16 02:01:25 | Nakkala (Kumbukkan Oya) | 1.40 | 🟢 Normal | -0.005 |  |
| 2026-12-16 02:01:10 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:00:29 | Glencourse (Kelani Ganga) | 11.23 | 🟢 Normal | -0.021 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 02:02:01 | Moraketiya (Walawe Ganga) | 3.10 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-16 02:02:19 | Manampitiya (Mahaweli Ganga) | 3.13 | 🟡 Alert | -0.021 |  |
| 2026-12-16 02:05:13 | Thawalama (Gin Ganga) | 2.64 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-16 01:06:31 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-16 02:24:39 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-16 02:05:52 | Hanwella (Kelani Ganga) | 3.08 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-16 02:07:26 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.47 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-16 01:20:15 | Putupaula (Kalu Ganga) | 1.28 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-16 02:06:20 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:07:11 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:04:12 | Galgamuwa (Mee Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:02:50 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:17:19 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:02:35 | Dunamale (Aththanagalu Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:02:21 | Katharagama (Menik Ganga) | -0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:05:00 | Badalgama (Maha Oya) | 3.31 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:01:30 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:05:41 | Urawa (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:14:47 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:01:10 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:06:12 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:01:25 | Nakkala (Kumbukkan Oya) | 1.40 | 🟢 Normal | -0.005 |  |
| 2026-12-16 02:07:27 | Giriulla (Maha Oya) | 2.17 | 🟢 Normal | -0.009 |  |
| 2026-12-16 02:02:02 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-16 02:02:33 | Siyambalanduwa (Heda Oya) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-16 02:03:40 | Thaldena (Mahaweli Ganga) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-12-15 18:00:11 | Weraganthota (Mahaweli Ganga) | -0.62 | 🟢 Normal | -0.011 |  |
| 2026-12-16 02:02:16 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | -0.011 |  |
| 2026-12-16 02:06:17 | Magura (Kalu Ganga) | 1.92 | 🟢 Normal | -0.011 |  |
| 2026-12-16 00:10:34 | Pitabeddara (Nilwala Ganga) | 1.19 | 🟢 Normal | -0.019 |  |
| 2026-12-16 02:01:43 | Peradeniya (Mahaweli Ganga) | 3.34 | 🟢 Normal | -0.020 |  |
| 2026-12-16 02:00:29 | Glencourse (Kelani Ganga) | 11.23 | 🟢 Normal | -0.021 |  |
| 2026-12-16 01:06:01 | Holombuwa (Kelani Ganga) | 0.88 | 🟢 Normal | -0.021 |  |
| 2026-12-16 02:02:11 | Panadugama (Nilwala Ganga) | 4.32 | 🟢 Normal | -0.027 |  |
| 2026-12-16 02:10:27 | Rathnapura (Kalu Ganga) | 2.62 | 🟢 Normal | -0.044 |  |
| 2026-12-16 02:01:34 | Moragaswewa (Deduru Oya) | 3.13 | 🟢 Normal | -0.050 |  |
| 2026-12-16 02:03:40 | Padiyathalawa (Maduru Oya) | 1.20 | 🟢 Normal | -0.052 |  |
| 2026-12-16 02:02:07 | Ellagawa (Kalu Ganga) | 7.11 | 🟢 Normal | -0.097 |  |
| 2026-12-16 02:04:43 | Deraniyagala (Kelani Ganga) | 1.12 | 🟢 Normal | -0.106 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)