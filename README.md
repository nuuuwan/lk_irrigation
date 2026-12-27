# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--27_09:03:23-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **353,799 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **19** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 09:03:23 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | -0.011 |  |
| 2026-12-27 09:03:11 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.30 | 🟢 Normal | -0.089 |  |
| 2026-12-27 09:03:07 | Siyambalanduwa (Heda Oya) | 1.37 | 🟢 Normal | -0.039 |  |
| 2026-12-27 09:03:04 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-27 09:02:58 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-27 09:02:56 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | -0.010 |  |
| 2026-12-27 09:02:52 | Baddegama (Gin Ganga) | 1.75 | 🟢 Normal | -0.029 |  |
| 2026-12-27 09:02:43 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-27 09:02:40 | Moragaswewa (Deduru Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-27 09:02:24 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-27 09:02:22 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-27 09:02:14 | Nakkala (Kumbukkan Oya) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-27 09:02:09 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | -0.030 |  |
| 2026-12-27 09:01:58 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-27 09:01:56 | Wellawaya (Kirindi Oya) | 1.34 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 09:01:50 | Manampitiya (Mahaweli Ganga) | 3.07 | 🟡 Alert | -0.020 |  |
| 2026-12-27 09:01:45 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-27 09:01:21 | Thanthirimale (Malwathu Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:22:28 | Rathnapura (Kalu Ganga) | 1.82 | 🟢 Normal | -0.045 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 09:01:50 | Manampitiya (Mahaweli Ganga) | 3.07 | 🟡 Alert | -0.020 |  |
| 2026-12-27 08:10:14 | Dunamale (Aththanagalu Oya) | 1.44 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-27 09:01:58 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-27 09:02:58 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-27 09:01:56 | Wellawaya (Kirindi Oya) | 1.34 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 08:05:10 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:01:32 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 09:02:24 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:16:54 | Horowpothana (Yan Oya) | 2.16 | 🟢 Normal | 0.000 |  |
| 2026-12-27 07:01:20 | Galgamuwa (Mee Oya) | 0.25 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:17:04 | Magura (Kalu Ganga) | 1.93 | 🟢 Normal | 0.000 |  |
| 2026-12-27 09:01:45 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-27 09:02:43 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:01:11 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 09:03:04 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:07:54 | Katharagama (Menik Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-27 09:01:21 | Thanthirimale (Malwathu Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-27 09:02:22 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-27 09:02:14 | Nakkala (Kumbukkan Oya) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:03:49 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:02:46 | Thaldena (Mahaweli Ganga) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-12-27 09:02:56 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | -0.010 |  |
| 2026-12-27 09:02:40 | Moragaswewa (Deduru Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:02:15 | Thalgahagoda (Nilwala Ganga) | 0.75 | 🟢 Normal | -0.011 |  |
| 2026-12-27 09:03:23 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | -0.011 |  |
| 2026-12-27 08:01:08 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | -0.012 |  |
| 2026-12-27 08:02:46 | Urawa (Nilwala Ganga) | 0.76 | 🟢 Normal | -0.012 |  |
| 2026-12-27 08:03:06 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | -0.021 |  |
| 2026-12-27 09:02:52 | Baddegama (Gin Ganga) | 1.75 | 🟢 Normal | -0.029 |  |
| 2026-12-27 09:02:09 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | -0.030 |  |
| 2026-12-27 08:04:53 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.039 |  |
| 2026-12-27 09:03:07 | Siyambalanduwa (Heda Oya) | 1.37 | 🟢 Normal | -0.039 |  |
| 2026-12-27 08:22:28 | Rathnapura (Kalu Ganga) | 1.82 | 🟢 Normal | -0.045 |  |
| 2026-12-27 08:14:00 | Thawalama (Gin Ganga) | 1.74 | 🟢 Normal | -0.047 |  |
| 2026-12-27 08:03:50 | Glencourse (Kelani Ganga) | 9.18 | 🟢 Normal | -0.051 |  |
| 2026-12-27 08:03:42 | Peradeniya (Mahaweli Ganga) | 1.90 | 🟢 Normal | -0.051 |  |
| 2026-12-27 08:09:53 | Panadugama (Nilwala Ganga) | 3.65 | 🟢 Normal | -0.070 |  |
| 2026-12-27 09:03:11 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.30 | 🟢 Normal | -0.089 |  |
| 2026-12-27 08:02:41 | Weraganthota (Mahaweli Ganga) | -0.88 | 🟢 Normal | -0.144 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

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

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)