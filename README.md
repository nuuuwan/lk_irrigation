# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_00:10:40-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **328,404 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Moraketiya — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Dunamale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 00:10:40 | Moraketiya (Walawe Ganga) | 3.08 | 🟡 Alert | 0.017 | 🔺 Rising |
| 2026-11-29 00:09:26 | Holombuwa (Kelani Ganga) | 1.05 | 🟢 Normal | -0.030 |  |
| 2026-11-29 00:09:00 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:07:04 | Baddegama (Gin Ganga) | 2.36 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-11-29 00:06:59 | Pitabeddara (Nilwala Ganga) | 2.04 | 🟢 Normal | 0.120 | 🔺 Rising |
| 2026-11-29 00:06:45 | Panadugama (Nilwala Ganga) | 5.41 | 🟡 Alert | 0.040 | 🔺 Rising |
| 2026-11-29 00:06:33 | Urawa (Nilwala Ganga) | 1.38 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-11-29 00:06:12 | Magura (Kalu Ganga) | 3.95 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-11-29 00:05:47 | Padiyathalawa (Maduru Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:05:35 | Glencourse (Kelani Ganga) | 10.97 | 🟢 Normal | -0.070 |  |
| 2026-11-29 00:05:35 | Rathnapura (Kalu Ganga) | 4.16 | 🟢 Normal | 0.295 | 🔺 Rising |
| 2026-11-29 00:04:31 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-11-29 00:04:26 | Peradeniya (Mahaweli Ganga) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:04:02 | Putupaula (Kalu Ganga) | 1.50 | 🟢 Normal | -0.091 |  |
| 2026-11-29 00:03:53 | Norwood (Kelani Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:03:29 | Norwood (Kelani Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:03:25 | Giriulla (Maha Oya) | 2.10 | 🟢 Normal | -0.020 |  |
| 2026-11-29 00:03:15 | Deraniyagala (Kelani Ganga) | 1.74 | 🟢 Normal | -0.170 |  |
| 2026-11-29 00:03:09 | Thanamalwila (Kirindi Oya) | 1.88 | 🟢 Normal | -0.022 |  |
| 2026-11-29 00:02:53 | Ellagawa (Kalu Ganga) | 6.29 | 🟢 Normal | -0.010 |  |
| 2026-11-29 00:02:52 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | -0.011 |  |
| 2026-11-29 00:02:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.07 | 🟡 Alert | 0.000 |  |
| 2026-11-29 00:02:35 | Manampitiya (Mahaweli Ganga) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-11-29 00:02:35 | Badalgama (Maha Oya) | 3.35 | 🟢 Normal | -0.031 |  |
| 2026-11-29 00:02:25 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | -0.040 |  |
| 2026-11-29 00:02:02 | Kuda Oya (Kirindi Oya) | 2.14 | 🟢 Normal | -0.011 |  |
| 2026-11-29 00:01:57 | Thalgahagoda (Nilwala Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:01:55 | Hanwella (Kelani Ganga) | 2.96 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:01:45 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:01:44 | Moragaswewa (Deduru Oya) | 1.76 | 🟢 Normal | -0.129 |  |
| 2026-11-29 00:01:10 | Nakkala (Kumbukkan Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:00:58 | Thawalama (Gin Ganga) | 2.87 | 🟢 Normal | 0.139 | 🔺 Rising |
| 2026-11-29 00:00:55 | Wellawaya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:00:11 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:59:42 | Peradeniya (Mahaweli Ganga) | 2.60 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 00:06:45 | Panadugama (Nilwala Ganga) | 5.41 | 🟡 Alert | 0.040 | 🔺 Rising |
| 2026-11-29 00:10:40 | Moraketiya (Walawe Ganga) | 3.08 | 🟡 Alert | 0.017 | 🔺 Rising |
| 2026-11-29 00:02:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.07 | 🟡 Alert | 0.000 |  |
| 2026-11-28 23:02:33 | Dunamale (Aththanagalu Oya) | 3.79 | 🟡 Alert | -0.020 |  |
| 2026-11-29 00:05:35 | Rathnapura (Kalu Ganga) | 4.16 | 🟢 Normal | 0.295 | 🔺 Rising |
| 2026-11-29 00:00:58 | Thawalama (Gin Ganga) | 2.87 | 🟢 Normal | 0.139 | 🔺 Rising |
| 2026-11-29 00:06:59 | Pitabeddara (Nilwala Ganga) | 2.04 | 🟢 Normal | 0.120 | 🔺 Rising |
| 2026-11-29 00:04:31 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-11-29 00:07:04 | Baddegama (Gin Ganga) | 2.36 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-11-29 00:06:12 | Magura (Kalu Ganga) | 3.95 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-11-29 00:06:33 | Urawa (Nilwala Ganga) | 1.38 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-11-28 18:01:41 | Thanthirimale (Malwathu Oya) | 1.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 00:00:55 | Wellawaya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:01:10 | Nakkala (Kumbukkan Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:01:45 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:07:22 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:03:53 | Norwood (Kelani Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:01:55 | Hanwella (Kelani Ganga) | 2.96 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:05:47 | Padiyathalawa (Maduru Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:00:11 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:09:00 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:04:26 | Peradeniya (Mahaweli Ganga) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:01:57 | Thalgahagoda (Nilwala Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-11-29 00:02:53 | Ellagawa (Kalu Ganga) | 6.29 | 🟢 Normal | -0.010 |  |
| 2026-11-29 00:02:35 | Manampitiya (Mahaweli Ganga) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-11-28 23:00:29 | Horowpothana (Yan Oya) | 2.31 | 🟢 Normal | -0.010 |  |
| 2026-11-29 00:02:52 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | -0.011 |  |
| 2026-11-29 00:02:02 | Kuda Oya (Kirindi Oya) | 2.14 | 🟢 Normal | -0.011 |  |
| 2026-11-29 00:03:25 | Giriulla (Maha Oya) | 2.10 | 🟢 Normal | -0.020 |  |
| 2026-11-29 00:03:09 | Thanamalwila (Kirindi Oya) | 1.88 | 🟢 Normal | -0.022 |  |
| 2026-11-28 18:03:25 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | -0.029 |  |
| 2026-11-29 00:09:26 | Holombuwa (Kelani Ganga) | 1.05 | 🟢 Normal | -0.030 |  |
| 2026-11-28 18:03:29 | Weraganthota (Mahaweli Ganga) | -1.52 | 🟢 Normal | -0.030 |  |
| 2026-11-29 00:02:35 | Badalgama (Maha Oya) | 3.35 | 🟢 Normal | -0.031 |  |
| 2026-11-29 00:02:25 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | -0.040 |  |
| 2026-11-29 00:05:35 | Glencourse (Kelani Ganga) | 10.97 | 🟢 Normal | -0.070 |  |
| 2026-11-29 00:04:02 | Putupaula (Kalu Ganga) | 1.50 | 🟢 Normal | -0.091 |  |
| 2026-11-29 00:01:44 | Moragaswewa (Deduru Oya) | 1.76 | 🟢 Normal | -0.129 |  |
| 2026-11-29 00:03:15 | Deraniyagala (Kelani Ganga) | 1.74 | 🟢 Normal | -0.170 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)