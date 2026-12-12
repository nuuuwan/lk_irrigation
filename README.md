# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_00:16:54-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **340,936 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 00:16:54 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:14:09 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | -0.009 |  |
| 2026-12-13 00:13:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.16 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:12:08 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-13 00:11:02 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:10:26 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | -0.043 |  |
| 2026-12-13 00:10:23 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:09:48 | Horowpothana (Yan Oya) | 2.38 | 🟢 Normal | -0.017 |  |
| 2026-12-13 00:09:47 | Thaldena (Mahaweli Ganga) | 1.44 | 🟢 Normal | -0.096 |  |
| 2026-12-13 00:09:41 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:07:38 | Thanamalwila (Kirindi Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:07:31 | Thawalama (Gin Ganga) | 1.68 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-13 00:07:08 | Padiyathalawa (Maduru Oya) | 1.90 | 🟢 Normal | -0.193 |  |
| 2026-12-13 00:07:04 | Badalgama (Maha Oya) | 2.90 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:06:55 | Katharagama (Menik Ganga) | 0.58 | 🟢 Normal | -0.132 |  |
| 2026-12-13 00:06:44 | Nawalapitiya (Mahaweli Ganga) | 1.53 | 🟢 Normal | -0.075 |  |
| 2026-12-13 00:06:24 | Rathnapura (Kalu Ganga) | 2.69 | 🟢 Normal | -0.068 |  |
| 2026-12-13 00:06:20 | Manampitiya (Mahaweli Ganga) | 3.17 | 🟡 Alert | 0.187 | 🔺 Rising |
| 2026-12-13 00:05:52 | Baddegama (Gin Ganga) | 1.30 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 00:05:41 | Deraniyagala (Kelani Ganga) | 0.87 | 🟢 Normal | -0.078 |  |
| 2026-12-13 00:05:33 | Putupaula (Kalu Ganga) | 0.48 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-13 00:05:15 | Glencourse (Kelani Ganga) | 11.05 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-13 00:04:53 | Magura (Kalu Ganga) | 2.79 | 🟢 Normal | 0.122 | 🔺 Rising |
| 2026-12-13 00:04:43 | Panadugama (Nilwala Ganga) | 3.47 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:04:42 | Panadugama (Nilwala Ganga) | 3.47 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:04:23 | Norwood (Kelani Ganga) | 1.08 | 🟢 Normal | -0.010 |  |
| 2026-12-13 00:04:20 | Panadugama (Nilwala Ganga) | 3.47 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:04:03 | Giriulla (Maha Oya) | 1.69 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 00:03:47 | Nakkala (Kumbukkan Oya) | 2.20 | 🟢 Normal | -0.123 |  |
| 2026-12-13 00:03:46 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:03:23 | Ellagawa (Kalu Ganga) | 5.65 | 🟢 Normal | 0.279 | 🔺 Rising |
| 2026-12-13 00:03:09 | Peradeniya (Mahaweli Ganga) | 3.50 | 🟢 Normal | -0.021 |  |
| 2026-12-13 00:03:08 | Hanwella (Kelani Ganga) | 2.44 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-12-13 00:02:23 | Thalgahagoda (Nilwala Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:01:43 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:01:10 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:01:06 | Moragaswewa (Deduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-12 23:56:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.16 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 00:06:20 | Manampitiya (Mahaweli Ganga) | 3.17 | 🟡 Alert | 0.187 | 🔺 Rising |
| 2026-12-12 18:00:44 | Thanthirimale (Malwathu Oya) | 6.00 | 🟡 Alert | -0.071 |  |
| 2026-12-13 00:03:23 | Ellagawa (Kalu Ganga) | 5.65 | 🟢 Normal | 0.279 | 🔺 Rising |
| 2026-12-13 00:04:53 | Magura (Kalu Ganga) | 2.79 | 🟢 Normal | 0.122 | 🔺 Rising |
| 2026-12-13 00:03:08 | Hanwella (Kelani Ganga) | 2.44 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-12-13 00:05:15 | Glencourse (Kelani Ganga) | 11.05 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-13 00:05:33 | Putupaula (Kalu Ganga) | 0.48 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-13 00:05:52 | Baddegama (Gin Ganga) | 1.30 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 00:07:31 | Thawalama (Gin Ganga) | 1.68 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-13 00:04:03 | Giriulla (Maha Oya) | 1.69 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 00:12:08 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-13 00:03:46 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:06:44 | Weraganthota (Mahaweli Ganga) | -0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:01:06 | Moragaswewa (Deduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:01:43 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:02:42 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:11:02 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:04:43 | Panadugama (Nilwala Ganga) | 3.47 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:10:23 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:09:41 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:16:54 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:07:04 | Badalgama (Maha Oya) | 2.90 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:02:23 | Thalgahagoda (Nilwala Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:01:10 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:07:38 | Thanamalwila (Kirindi Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:13:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.16 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:14:09 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | -0.009 |  |
| 2026-12-13 00:04:23 | Norwood (Kelani Ganga) | 1.08 | 🟢 Normal | -0.010 |  |
| 2026-12-13 00:09:48 | Horowpothana (Yan Oya) | 2.38 | 🟢 Normal | -0.017 |  |
| 2026-12-13 00:03:09 | Peradeniya (Mahaweli Ganga) | 3.50 | 🟢 Normal | -0.021 |  |
| 2026-12-13 00:10:26 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | -0.043 |  |
| 2026-12-12 23:02:29 | Siyambalanduwa (Heda Oya) | 1.80 | 🟢 Normal | -0.060 |  |
| 2026-12-13 00:06:24 | Rathnapura (Kalu Ganga) | 2.69 | 🟢 Normal | -0.068 |  |
| 2026-12-13 00:06:44 | Nawalapitiya (Mahaweli Ganga) | 1.53 | 🟢 Normal | -0.075 |  |
| 2026-12-13 00:05:41 | Deraniyagala (Kelani Ganga) | 0.87 | 🟢 Normal | -0.078 |  |
| 2026-12-13 00:09:47 | Thaldena (Mahaweli Ganga) | 1.44 | 🟢 Normal | -0.096 |  |
| 2026-12-13 00:03:47 | Nakkala (Kumbukkan Oya) | 2.20 | 🟢 Normal | -0.123 |  |
| 2026-12-13 00:06:55 | Katharagama (Menik Ganga) | 0.58 | 🟢 Normal | -0.132 |  |
| 2026-12-13 00:07:08 | Padiyathalawa (Maduru Oya) | 1.90 | 🟢 Normal | -0.193 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)