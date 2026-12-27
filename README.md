# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--27_08:22:28-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **353,781 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 08:22:28 | Rathnapura (Kalu Ganga) | 1.82 | 🟢 Normal | -0.045 |  |
| 2026-12-27 08:17:04 | Magura (Kalu Ganga) | 1.93 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:16:54 | Horowpothana (Yan Oya) | 2.16 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:14:00 | Thawalama (Gin Ganga) | 1.74 | 🟢 Normal | -0.047 |  |
| 2026-12-27 08:10:14 | Dunamale (Aththanagalu Oya) | 1.44 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-27 08:09:53 | Panadugama (Nilwala Ganga) | 3.65 | 🟢 Normal | -0.070 |  |
| 2026-12-27 08:09:53 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:09:34 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:08:57 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.38 | 🟢 Normal | -0.117 |  |
| 2026-12-27 08:07:54 | Katharagama (Menik Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:06:04 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:05:25 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | -0.011 |  |
| 2026-12-27 08:05:10 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:04:53 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.039 |  |
| 2026-12-27 08:03:56 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:03:50 | Glencourse (Kelani Ganga) | 9.18 | 🟢 Normal | -0.051 |  |
| 2026-12-27 08:03:49 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:03:42 | Peradeniya (Mahaweli Ganga) | 1.90 | 🟢 Normal | -0.051 |  |
| 2026-12-27 08:03:29 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:03:11 | Badalgama (Maha Oya) | 2.36 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:03:11 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-27 08:03:06 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | -0.021 |  |
| 2026-12-27 08:02:46 | Urawa (Nilwala Ganga) | 0.76 | 🟢 Normal | -0.012 |  |
| 2026-12-27 08:02:46 | Thaldena (Mahaweli Ganga) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:02:41 | Weraganthota (Mahaweli Ganga) | -0.88 | 🟢 Normal | -0.144 |  |
| 2026-12-27 08:02:26 | Wellawaya (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:02:15 | Thalgahagoda (Nilwala Ganga) | 0.75 | 🟢 Normal | -0.011 |  |
| 2026-12-27 08:02:15 | Manampitiya (Mahaweli Ganga) | 3.09 | 🟡 Alert | 0.000 |  |
| 2026-12-27 08:01:48 | Siyambalanduwa (Heda Oya) | 1.41 | 🟢 Normal | -0.041 |  |
| 2026-12-27 08:01:41 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.096 |  |
| 2026-12-27 08:01:33 | Baddegama (Gin Ganga) | 1.78 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:01:32 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:01:27 | Thanthirimale (Malwathu Oya) | 1.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 08:01:18 | Ellagawa (Kalu Ganga) | 5.13 | 🟢 Normal | -0.020 |  |
| 2026-12-27 08:01:11 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:01:08 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | -0.012 |  |
| 2026-12-27 08:01:03 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:00:33 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 08:02:15 | Manampitiya (Mahaweli Ganga) | 3.09 | 🟡 Alert | 0.000 |  |
| 2026-12-27 08:10:14 | Dunamale (Aththanagalu Oya) | 1.44 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-27 08:03:11 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-27 08:01:27 | Thanthirimale (Malwathu Oya) | 1.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 08:05:10 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:02:26 | Wellawaya (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:09:53 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:01:32 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:03:29 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:16:54 | Horowpothana (Yan Oya) | 2.16 | 🟢 Normal | 0.000 |  |
| 2026-12-27 07:01:20 | Galgamuwa (Mee Oya) | 0.25 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:17:04 | Magura (Kalu Ganga) | 1.93 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:09:34 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:01:11 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:00:33 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:07:54 | Katharagama (Menik Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:06:04 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:03:56 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:03:49 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:02:46 | Thaldena (Mahaweli Ganga) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:01:33 | Baddegama (Gin Ganga) | 1.78 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:01:03 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:03:11 | Badalgama (Maha Oya) | 2.36 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:05:25 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | -0.011 |  |
| 2026-12-27 08:02:15 | Thalgahagoda (Nilwala Ganga) | 0.75 | 🟢 Normal | -0.011 |  |
| 2026-12-27 08:01:08 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | -0.012 |  |
| 2026-12-27 08:02:46 | Urawa (Nilwala Ganga) | 0.76 | 🟢 Normal | -0.012 |  |
| 2026-12-27 08:01:18 | Ellagawa (Kalu Ganga) | 5.13 | 🟢 Normal | -0.020 |  |
| 2026-12-27 08:03:06 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | -0.021 |  |
| 2026-12-27 08:04:53 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.039 |  |
| 2026-12-27 08:01:48 | Siyambalanduwa (Heda Oya) | 1.41 | 🟢 Normal | -0.041 |  |
| 2026-12-27 08:22:28 | Rathnapura (Kalu Ganga) | 1.82 | 🟢 Normal | -0.045 |  |
| 2026-12-27 08:14:00 | Thawalama (Gin Ganga) | 1.74 | 🟢 Normal | -0.047 |  |
| 2026-12-27 08:03:50 | Glencourse (Kelani Ganga) | 9.18 | 🟢 Normal | -0.051 |  |
| 2026-12-27 08:03:42 | Peradeniya (Mahaweli Ganga) | 1.90 | 🟢 Normal | -0.051 |  |
| 2026-12-27 08:09:53 | Panadugama (Nilwala Ganga) | 3.65 | 🟢 Normal | -0.070 |  |
| 2026-12-27 08:01:41 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.096 |  |
| 2026-12-27 08:08:57 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.38 | 🟢 Normal | -0.117 |  |
| 2026-12-27 08:02:41 | Weraganthota (Mahaweli Ganga) | -0.88 | 🟢 Normal | -0.144 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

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

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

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

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)