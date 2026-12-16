# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--16_08:14:03-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,916 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 08:14:03 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-16 08:11:20 | Baddegama (Gin Ganga) | 2.25 | 🟢 Normal | -0.029 |  |
| 2026-12-16 08:11:17 | Moragaswewa (Deduru Oya) | 2.60 | 🟢 Normal | -0.078 |  |
| 2026-12-16 08:09:32 | Putupaula (Kalu Ganga) | 1.47 | 🟢 Normal | -0.035 |  |
| 2026-12-16 08:07:37 | Galgamuwa (Mee Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-16 08:07:01 | Glencourse (Kelani Ganga) | 10.73 | 🟢 Normal | -0.101 |  |
| 2026-12-16 08:07:00 | Badalgama (Maha Oya) | 3.20 | 🟢 Normal | -0.048 |  |
| 2026-12-16 08:06:50 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 08:06:10 | Urawa (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-16 08:06:07 | Giriulla (Maha Oya) | 2.04 | 🟢 Normal | -0.050 |  |
| 2026-12-16 08:05:39 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-16 08:05:37 | Katharagama (Menik Ganga) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-16 08:05:34 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | -0.020 |  |
| 2026-12-16 08:04:50 | Thawalama (Gin Ganga) | 2.00 | 🟢 Normal | -0.058 |  |
| 2026-12-16 08:04:43 | Dunamale (Aththanagalu Oya) | 2.48 | 🟢 Normal | -0.010 |  |
| 2026-12-16 08:04:34 | Thanthirimale (Malwathu Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-16 08:04:10 | Panadugama (Nilwala Ganga) | 4.45 | 🟢 Normal | -0.010 |  |
| 2026-12-16 08:04:03 | Magura (Kalu Ganga) | 2.09 | 🟢 Normal | -0.020 |  |
| 2026-12-16 08:03:26 | Peradeniya (Mahaweli Ganga) | 3.30 | 🟢 Normal | -0.021 |  |
| 2026-12-16 08:03:18 | Ellagawa (Kalu Ganga) | 6.65 | 🟢 Normal | -0.050 |  |
| 2026-12-16 08:03:10 | Rathnapura (Kalu Ganga) | 2.26 | 🟢 Normal | -0.070 |  |
| 2026-12-16 08:03:05 | Manampitiya (Mahaweli Ganga) | 2.97 | 🟢 Normal | -0.010 |  |
| 2026-12-16 08:03:02 | Thaldena (Mahaweli Ganga) | 0.84 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-16 08:02:53 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 08:02:40 | Deraniyagala (Kelani Ganga) | 0.86 | 🟢 Normal | -0.061 |  |
| 2026-12-16 08:02:40 | Nagalagam Street (Kelani Ganga) | 0.59 | 🟢 Normal | -0.073 |  |
| 2026-12-16 08:02:36 | Hanwella (Kelani Ganga) | 2.91 | 🟢 Normal | -0.042 |  |
| 2026-12-16 08:02:27 | Moraketiya (Walawe Ganga) | 3.30 | 🟡 Alert | 0.240 | 🔺 Rising |
| 2026-12-16 08:02:27 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | -0.010 |  |
| 2026-12-16 08:02:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.80 | 🟢 Normal | 0.205 | 🔺 Rising |
| 2026-12-16 08:02:08 | Wellawaya (Kirindi Oya) | 1.10 | 🟢 Normal | -0.051 |  |
| 2026-12-16 08:01:56 | Weraganthota (Mahaweli Ganga) | -0.97 | 🟢 Normal | -0.078 |  |
| 2026-12-16 08:01:48 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 08:01:44 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-16 08:01:24 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | -0.011 |  |
| 2026-12-16 08:01:23 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 08:00:35 | Nakkala (Kumbukkan Oya) | 1.37 | 🟢 Normal | 0.000 |  |
| 2026-12-16 08:00:20 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 08:02:27 | Moraketiya (Walawe Ganga) | 3.30 | 🟡 Alert | 0.240 | 🔺 Rising |
| 2026-12-16 08:02:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.80 | 🟢 Normal | 0.205 | 🔺 Rising |
| 2026-12-16 08:03:02 | Thaldena (Mahaweli Ganga) | 0.84 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-16 08:06:50 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 08:02:53 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 08:00:35 | Nakkala (Kumbukkan Oya) | 1.37 | 🟢 Normal | 0.000 |  |
| 2026-12-16 08:01:44 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-16 08:01:48 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 08:07:37 | Galgamuwa (Mee Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-16 08:14:03 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-16 08:01:23 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 08:05:37 | Katharagama (Menik Ganga) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-16 08:04:34 | Thanthirimale (Malwathu Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-16 08:06:10 | Urawa (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:03:27 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 08:00:20 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:13:32 | Horowpothana (Yan Oya) | 2.39 | 🟢 Normal | -0.008 |  |
| 2026-12-16 08:04:43 | Dunamale (Aththanagalu Oya) | 2.48 | 🟢 Normal | -0.010 |  |
| 2026-12-16 08:03:05 | Manampitiya (Mahaweli Ganga) | 2.97 | 🟢 Normal | -0.010 |  |
| 2026-12-16 08:02:27 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | -0.010 |  |
| 2026-12-16 08:04:10 | Panadugama (Nilwala Ganga) | 4.45 | 🟢 Normal | -0.010 |  |
| 2026-12-16 08:01:24 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | -0.011 |  |
| 2026-12-16 08:04:03 | Magura (Kalu Ganga) | 2.09 | 🟢 Normal | -0.020 |  |
| 2026-12-16 08:05:34 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | -0.020 |  |
| 2026-12-16 08:03:26 | Peradeniya (Mahaweli Ganga) | 3.30 | 🟢 Normal | -0.021 |  |
| 2026-12-16 08:11:20 | Baddegama (Gin Ganga) | 2.25 | 🟢 Normal | -0.029 |  |
| 2026-12-16 08:09:32 | Putupaula (Kalu Ganga) | 1.47 | 🟢 Normal | -0.035 |  |
| 2026-12-16 08:02:36 | Hanwella (Kelani Ganga) | 2.91 | 🟢 Normal | -0.042 |  |
| 2026-12-16 08:07:00 | Badalgama (Maha Oya) | 3.20 | 🟢 Normal | -0.048 |  |
| 2026-12-16 08:06:07 | Giriulla (Maha Oya) | 2.04 | 🟢 Normal | -0.050 |  |
| 2026-12-16 08:03:18 | Ellagawa (Kalu Ganga) | 6.65 | 🟢 Normal | -0.050 |  |
| 2026-12-16 08:02:08 | Wellawaya (Kirindi Oya) | 1.10 | 🟢 Normal | -0.051 |  |
| 2026-12-16 08:04:50 | Thawalama (Gin Ganga) | 2.00 | 🟢 Normal | -0.058 |  |
| 2026-12-16 08:02:40 | Deraniyagala (Kelani Ganga) | 0.86 | 🟢 Normal | -0.061 |  |
| 2026-12-16 08:03:10 | Rathnapura (Kalu Ganga) | 2.26 | 🟢 Normal | -0.070 |  |
| 2026-12-16 08:02:40 | Nagalagam Street (Kelani Ganga) | 0.59 | 🟢 Normal | -0.073 |  |
| 2026-12-16 08:11:17 | Moragaswewa (Deduru Oya) | 2.60 | 🟢 Normal | -0.078 |  |
| 2026-12-16 08:01:56 | Weraganthota (Mahaweli Ganga) | -0.97 | 🟢 Normal | -0.078 |  |
| 2026-12-16 08:07:01 | Glencourse (Kelani Ganga) | 10.73 | 🟢 Normal | -0.101 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)