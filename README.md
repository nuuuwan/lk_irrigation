# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--16_04:12:07-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,762 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 04:12:07 | Magura (Kalu Ganga) | 1.99 | 🟢 Normal | 0.132 | 🔺 Rising |
| 2026-12-16 04:10:57 | Holombuwa (Kelani Ganga) | 0.85 | 🟢 Normal | -0.009 |  |
| 2026-12-16 04:09:43 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-16 04:08:57 | Putupaula (Kalu Ganga) | 1.39 | 🟢 Normal | 0.095 | 🔺 Rising |
| 2026-12-16 04:06:42 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-16 04:06:34 | Siyambalanduwa (Heda Oya) | 1.10 | 🟢 Normal | -0.057 |  |
| 2026-12-16 04:06:15 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-16 04:06:04 | Thaldena (Mahaweli Ganga) | 0.85 | 🟢 Normal | -0.009 |  |
| 2026-12-16 04:05:49 | Katharagama (Menik Ganga) | -0.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 04:05:37 | Rathnapura (Kalu Ganga) | 2.51 | 🟢 Normal | -0.058 |  |
| 2026-12-16 04:04:50 | Hanwella (Kelani Ganga) | 3.10 | 🟢 Normal | 0.000 |  |
| 2026-12-16 04:04:44 | Badalgama (Maha Oya) | 3.30 | 🟢 Normal | 0.000 |  |
| 2026-12-16 04:04:41 | Manampitiya (Mahaweli Ganga) | 2.98 | 🟢 Normal | -0.020 |  |
| 2026-12-16 04:04:36 | Thawalama (Gin Ganga) | 2.42 | 🟢 Normal | -0.175 |  |
| 2026-12-16 04:04:19 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | -0.140 |  |
| 2026-12-16 04:03:52 | Moragaswewa (Deduru Oya) | 2.96 | 🟢 Normal | -0.087 |  |
| 2026-12-16 04:03:42 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 04:03:28 | Giriulla (Maha Oya) | 2.15 | 🟢 Normal | -0.010 |  |
| 2026-12-16 04:03:22 | Ellagawa (Kalu Ganga) | 6.95 | 🟢 Normal | -0.075 |  |
| 2026-12-16 04:02:50 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | -1.200 |  |
| 2026-12-16 04:02:47 | Urawa (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 04:02:44 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.54 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-16 04:02:39 | Deraniyagala (Kelani Ganga) | 0.98 | 🟢 Normal | -0.082 |  |
| 2026-12-16 04:02:39 | Norwood (Kelani Ganga) | 0.88 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-16 04:02:20 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | -1.200 |  |
| 2026-12-16 04:02:09 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | 0.000 |  |
| 2026-12-16 04:02:06 | Panadugama (Nilwala Ganga) | 4.41 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-16 04:01:50 | Wellawaya (Kirindi Oya) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-16 04:01:11 | Glencourse (Kelani Ganga) | 11.15 | 🟢 Normal | -0.050 |  |
| 2026-12-16 04:01:09 | Nakkala (Kumbukkan Oya) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-16 04:00:43 | Moraketiya (Walawe Ganga) | 3.15 | 🟡 Alert | 0.030 | 🔺 Rising |
| 2026-12-16 04:00:32 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-16 04:00:19 | Peradeniya (Mahaweli Ganga) | 3.32 | 🟢 Normal | -0.011 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 04:00:43 | Moraketiya (Walawe Ganga) | 3.15 | 🟡 Alert | 0.030 | 🔺 Rising |
| 2026-12-16 04:12:07 | Magura (Kalu Ganga) | 1.99 | 🟢 Normal | 0.132 | 🔺 Rising |
| 2026-12-16 04:08:57 | Putupaula (Kalu Ganga) | 1.39 | 🟢 Normal | 0.095 | 🔺 Rising |
| 2026-12-16 04:02:06 | Panadugama (Nilwala Ganga) | 4.41 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-16 04:02:44 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.54 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-16 04:02:39 | Norwood (Kelani Ganga) | 0.88 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-16 04:03:42 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 04:05:49 | Katharagama (Menik Ganga) | -0.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 03:07:48 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:04:12 | Galgamuwa (Mee Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-16 04:06:15 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-16 04:04:50 | Hanwella (Kelani Ganga) | 3.10 | 🟢 Normal | 0.000 |  |
| 2026-12-16 04:02:09 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | 0.000 |  |
| 2026-12-16 04:09:43 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:02:35 | Dunamale (Aththanagalu Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2026-12-16 04:04:44 | Badalgama (Maha Oya) | 3.30 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:01:30 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-16 04:02:47 | Urawa (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 03:06:47 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 04:00:32 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-16 04:10:57 | Holombuwa (Kelani Ganga) | 0.85 | 🟢 Normal | -0.009 |  |
| 2026-12-16 04:06:04 | Thaldena (Mahaweli Ganga) | 0.85 | 🟢 Normal | -0.009 |  |
| 2026-12-16 04:06:42 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-16 04:01:50 | Wellawaya (Kirindi Oya) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-16 04:03:28 | Giriulla (Maha Oya) | 2.15 | 🟢 Normal | -0.010 |  |
| 2026-12-16 04:01:09 | Nakkala (Kumbukkan Oya) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-16 04:00:19 | Peradeniya (Mahaweli Ganga) | 3.32 | 🟢 Normal | -0.011 |  |
| 2026-12-15 18:00:11 | Weraganthota (Mahaweli Ganga) | -0.62 | 🟢 Normal | -0.011 |  |
| 2026-12-16 04:04:41 | Manampitiya (Mahaweli Ganga) | 2.98 | 🟢 Normal | -0.020 |  |
| 2026-12-16 03:01:17 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | -0.021 |  |
| 2026-12-16 04:01:11 | Glencourse (Kelani Ganga) | 11.15 | 🟢 Normal | -0.050 |  |
| 2026-12-16 04:06:34 | Siyambalanduwa (Heda Oya) | 1.10 | 🟢 Normal | -0.057 |  |
| 2026-12-16 04:05:37 | Rathnapura (Kalu Ganga) | 2.51 | 🟢 Normal | -0.058 |  |
| 2026-12-16 04:03:22 | Ellagawa (Kalu Ganga) | 6.95 | 🟢 Normal | -0.075 |  |
| 2026-12-16 04:02:39 | Deraniyagala (Kelani Ganga) | 0.98 | 🟢 Normal | -0.082 |  |
| 2026-12-16 04:03:52 | Moragaswewa (Deduru Oya) | 2.96 | 🟢 Normal | -0.087 |  |
| 2026-12-16 04:04:19 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | -0.140 |  |
| 2026-12-16 04:04:36 | Thawalama (Gin Ganga) | 2.42 | 🟢 Normal | -0.175 |  |
| 2026-12-16 04:02:50 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | -1.200 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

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

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)