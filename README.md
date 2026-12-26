# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--26_09:03:14-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,899 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **25** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 09:03:14 | Magura (Kalu Ganga) | 2.33 | 🟢 Normal | -0.128 |  |
| 2026-12-26 09:03:03 | Kithulgala (Kelani Ganga) | 1.21 | 🟢 Normal | -0.389 |  |
| 2026-12-26 09:03:00 | Urawa (Nilwala Ganga) | 0.90 | 🟢 Normal | -0.052 |  |
| 2026-12-26 09:02:56 | Dunamale (Aththanagalu Oya) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:02:43 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | -0.010 |  |
| 2026-12-26 09:02:42 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:02:20 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | -0.011 |  |
| 2026-12-26 09:02:11 | Giriulla (Maha Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-26 09:02:11 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | -0.014 |  |
| 2026-12-26 09:02:08 | Ellagawa (Kalu Ganga) | 5.35 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 09:01:58 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-26 09:01:55 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:01:53 | Nakkala (Kumbukkan Oya) | 1.78 | 🟢 Normal | -0.030 |  |
| 2026-12-26 09:01:44 | Manampitiya (Mahaweli Ganga) | 3.97 | 🟡 Alert | 0.021 | 🔺 Rising |
| 2026-12-26 09:01:43 | Weraganthota (Mahaweli Ganga) | -0.48 | 🟢 Normal | -0.194 |  |
| 2026-12-26 09:01:23 | Peradeniya (Mahaweli Ganga) | 1.97 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-26 09:01:19 | Horowpothana (Yan Oya) | 2.24 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:01:06 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | -0.016 |  |
| 2026-12-26 09:01:00 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-26 09:00:54 | Moragaswewa (Deduru Oya) | 0.17 | 🟢 Normal | -1.014 |  |
| 2026-12-26 08:50:59 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:37:41 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:26:02 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:23:15 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | -0.016 |  |
| 2026-12-26 08:22:02 | Baddegama (Gin Ganga) | 2.20 | 🟢 Normal | -0.009 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 09:01:44 | Manampitiya (Mahaweli Ganga) | 3.97 | 🟡 Alert | 0.021 | 🔺 Rising |
| 2026-12-26 08:05:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.96 | 🟢 Normal | 0.299 | 🔺 Rising |
| 2026-12-26 06:06:24 | Thaldena (Mahaweli Ganga) | 1.10 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-26 09:01:00 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-26 08:04:58 | Panadugama (Nilwala Ganga) | 4.25 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-26 09:01:23 | Peradeniya (Mahaweli Ganga) | 1.97 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-26 08:03:22 | Katharagama (Menik Ganga) | 0.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 09:02:08 | Ellagawa (Kalu Ganga) | 5.35 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 08:04:12 | Holombuwa (Kelani Ganga) | 0.51 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 09:01:55 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:01:19 | Horowpothana (Yan Oya) | 2.24 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:02:42 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:37:41 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:03:11 | Hanwella (Kelani Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:02:56 | Dunamale (Aththanagalu Oya) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:03:07 | Badalgama (Maha Oya) | 2.43 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:00:38 | Thanthirimale (Malwathu Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:50:59 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:22:02 | Baddegama (Gin Ganga) | 2.20 | 🟢 Normal | -0.009 |  |
| 2026-12-26 09:02:43 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | -0.010 |  |
| 2026-12-26 09:01:58 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-26 09:02:11 | Giriulla (Maha Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-26 08:01:26 | Galgamuwa (Mee Oya) | 0.26 | 🟢 Normal | -0.011 |  |
| 2026-12-26 09:02:20 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | -0.011 |  |
| 2026-12-26 09:02:11 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | -0.014 |  |
| 2026-12-26 09:01:06 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | -0.016 |  |
| 2026-12-26 08:07:57 | Thawalama (Gin Ganga) | 1.83 | 🟢 Normal | -0.023 |  |
| 2026-12-26 08:00:53 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | -0.024 |  |
| 2026-12-26 08:05:52 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | -0.029 |  |
| 2026-12-26 09:01:53 | Nakkala (Kumbukkan Oya) | 1.78 | 🟢 Normal | -0.030 |  |
| 2026-12-26 09:03:00 | Urawa (Nilwala Ganga) | 0.90 | 🟢 Normal | -0.052 |  |
| 2026-12-26 08:08:21 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.061 |  |
| 2026-12-26 08:02:31 | Padiyathalawa (Maduru Oya) | 1.90 | 🟢 Normal | -0.098 |  |
| 2026-12-26 08:04:44 | Rathnapura (Kalu Ganga) | 1.77 | 🟢 Normal | -0.124 |  |
| 2026-12-26 09:03:14 | Magura (Kalu Ganga) | 2.33 | 🟢 Normal | -0.128 |  |
| 2026-12-26 08:05:10 | Siyambalanduwa (Heda Oya) | 2.91 | 🟢 Normal | -0.137 |  |
| 2026-12-26 09:01:43 | Weraganthota (Mahaweli Ganga) | -0.48 | 🟢 Normal | -0.194 |  |
| 2026-12-26 09:03:03 | Kithulgala (Kelani Ganga) | 1.21 | 🟢 Normal | -0.389 |  |
| 2026-12-26 09:00:54 | Moragaswewa (Deduru Oya) | 0.17 | 🟢 Normal | -1.014 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)