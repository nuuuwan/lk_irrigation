# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--28_22:02:57-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **328,313 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Moraketiya — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Dunamale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **15** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-28 22:02:57 | Giriulla (Maha Oya) | 2.16 | 🟢 Normal | -0.040 |  |
| 2026-11-28 22:02:52 | Deraniyagala (Kelani Ganga) | 1.36 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-11-28 22:02:29 | Kithulgala (Kelani Ganga) | 1.89 | 🟢 Normal | 0.000 |  |
| 2026-11-28 22:02:25 | Manampitiya (Mahaweli Ganga) | 1.72 | 🟢 Normal | -0.030 |  |
| 2026-11-28 22:02:22 | Norwood (Kelani Ganga) | 1.02 | 🟢 Normal | -0.011 |  |
| 2026-11-28 22:02:15 | Dunamale (Aththanagalu Oya) | 3.81 | 🟡 Alert | -0.021 |  |
| 2026-11-28 22:02:12 | Glencourse (Kelani Ganga) | 11.17 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-11-28 22:02:11 | Nawalapitiya (Mahaweli Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-11-28 22:02:10 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-11-28 22:01:47 | Nakkala (Kumbukkan Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-11-28 22:01:23 | Moragaswewa (Deduru Oya) | 1.97 | 🟢 Normal | -0.111 |  |
| 2026-11-28 22:01:19 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | 0.000 |  |
| 2026-11-28 22:01:13 | Padiyathalawa (Maduru Oya) | 0.58 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-11-28 22:00:43 | Moraketiya (Walawe Ganga) | 3.06 | 🟡 Alert | 0.000 |  |
| 2026-11-28 22:00:18 | Peradeniya (Mahaweli Ganga) | 2.65 | 🟢 Normal | 0.031 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-28 21:05:17 | Panadugama (Nilwala Ganga) | 5.26 | 🟡 Alert | 0.091 | 🔺 Rising |
| 2026-11-28 22:00:43 | Moraketiya (Walawe Ganga) | 3.06 | 🟡 Alert | 0.000 |  |
| 2026-11-28 21:05:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.08 | 🟡 Alert | 0.000 |  |
| 2026-11-28 22:02:15 | Dunamale (Aththanagalu Oya) | 3.81 | 🟡 Alert | -0.021 |  |
| 2026-11-28 21:09:17 | Rathnapura (Kalu Ganga) | 2.93 | 🟢 Normal | 0.295 | 🔺 Rising |
| 2026-11-28 21:01:27 | Thawalama (Gin Ganga) | 2.53 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-11-28 21:02:22 | Magura (Kalu Ganga) | 3.86 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-11-28 21:03:40 | Pitabeddara (Nilwala Ganga) | 1.77 | 🟢 Normal | 0.077 | 🔺 Rising |
| 2026-11-28 22:02:12 | Glencourse (Kelani Ganga) | 11.17 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-11-28 22:02:52 | Deraniyagala (Kelani Ganga) | 1.36 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-11-28 22:00:18 | Peradeniya (Mahaweli Ganga) | 2.65 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-11-28 21:06:40 | Baddegama (Gin Ganga) | 2.10 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-11-28 22:01:13 | Padiyathalawa (Maduru Oya) | 0.58 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-11-28 18:01:41 | Thanthirimale (Malwathu Oya) | 1.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-28 22:02:29 | Kithulgala (Kelani Ganga) | 1.89 | 🟢 Normal | 0.000 |  |
| 2026-11-28 22:01:47 | Nakkala (Kumbukkan Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-11-28 22:02:11 | Nawalapitiya (Mahaweli Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-11-28 21:19:36 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-28 22:01:19 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | 0.000 |  |
| 2026-11-28 21:10:19 | Hanwella (Kelani Ganga) | 2.91 | 🟢 Normal | 0.000 |  |
| 2026-11-28 22:02:10 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-11-28 21:01:39 | Putupaula (Kalu Ganga) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-11-28 21:06:05 | Urawa (Nilwala Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-11-28 21:11:24 | Thalgahagoda (Nilwala Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-11-28 21:04:51 | Thanamalwila (Kirindi Oya) | 1.91 | 🟢 Normal | -0.010 |  |
| 2026-11-28 21:02:43 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | -0.010 |  |
| 2026-11-28 21:02:23 | Kuda Oya (Kirindi Oya) | 2.16 | 🟢 Normal | -0.010 |  |
| 2026-11-28 22:02:22 | Norwood (Kelani Ganga) | 1.02 | 🟢 Normal | -0.011 |  |
| 2026-11-28 21:07:06 | Holombuwa (Kelani Ganga) | 1.10 | 🟢 Normal | -0.018 |  |
| 2026-11-28 18:03:25 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | -0.029 |  |
| 2026-11-28 18:03:29 | Weraganthota (Mahaweli Ganga) | -1.52 | 🟢 Normal | -0.030 |  |
| 2026-11-28 22:02:25 | Manampitiya (Mahaweli Ganga) | 1.72 | 🟢 Normal | -0.030 |  |
| 2026-11-28 21:02:36 | Badalgama (Maha Oya) | 3.48 | 🟢 Normal | -0.031 |  |
| 2026-11-28 21:03:23 | Thaldena (Mahaweli Ganga) | 0.67 | 🟢 Normal | -0.032 |  |
| 2026-11-28 22:02:57 | Giriulla (Maha Oya) | 2.16 | 🟢 Normal | -0.040 |  |
| 2026-11-28 21:04:51 | Ellagawa (Kalu Ganga) | 6.42 | 🟢 Normal | -0.077 |  |
| 2026-11-28 21:02:02 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.092 |  |
| 2026-11-28 22:01:23 | Moragaswewa (Deduru Oya) | 1.97 | 🟢 Normal | -0.111 |  |
| 2026-11-28 21:00:12 | Wellawaya (Kirindi Oya) | 0.49 | 🟢 Normal | -1.015 |  |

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

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)