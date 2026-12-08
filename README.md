# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--08_14:19:05-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,002 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Moragaswewa — Alert; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 14:19:05 | Horowpothana (Yan Oya) | 6.99 | 🟡 Alert | 0.026 | 🔺 Rising |
| 2026-12-08 14:14:05 | Dunamale (Aththanagalu Oya) | 1.97 | 🟢 Normal | -0.026 |  |
| 2026-12-08 14:13:37 | Galgamuwa (Mee Oya) | 4.69 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-08 14:11:38 | Yaka Wewa (Ma Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-08 14:09:57 | Deraniyagala (Kelani Ganga) | 0.74 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-08 14:09:51 | Moraketiya (Walawe Ganga) | 1.98 | 🟢 Normal | 0.000 |  |
| 2026-12-08 14:09:51 | Badalgama (Maha Oya) | 3.80 | 🟢 Normal | -0.028 |  |
| 2026-12-08 14:09:40 | Magura (Kalu Ganga) | 1.78 | 🟢 Normal | -0.009 |  |
| 2026-12-08 14:08:28 | Panadugama (Nilwala Ganga) | 5.11 | 🟡 Alert | 0.000 |  |
| 2026-12-08 14:08:10 | Holombuwa (Kelani Ganga) | 1.30 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-08 14:08:06 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-08 14:07:51 | Glencourse (Kelani Ganga) | 10.51 | 🟢 Normal | -0.047 |  |
| 2026-12-08 14:07:47 | Panadugama (Nilwala Ganga) | 5.11 | 🟡 Alert | 0.000 |  |
| 2026-12-08 14:07:33 | Padiyathalawa (Maduru Oya) | 3.00 | 🟢 Normal | 0.671 | 🔺 Rising |
| 2026-12-08 14:06:14 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 14:05:12 | Katharagama (Menik Ganga) | 1.05 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-08 14:05:02 | Baddegama (Gin Ganga) | 1.95 | 🟢 Normal | -0.032 |  |
| 2026-12-08 14:04:56 | Wellawaya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-08 14:04:45 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-08 14:04:37 | Pitabeddara (Nilwala Ganga) | 1.64 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-08 14:04:27 | Putupaula (Kalu Ganga) | 0.66 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-08 14:04:22 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-08 14:04:21 | Nawalapitiya (Mahaweli Ganga) | 1.43 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-08 14:04:17 | Manampitiya (Mahaweli Ganga) | 5.18 | 🟠 Minor Flood | 0.026 | 🔺 Rising |
| 2026-12-08 14:04:15 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-08 14:03:59 | Nakkala (Kumbukkan Oya) | 2.52 | 🟢 Normal | 0.312 | 🔺 Rising |
| 2026-12-08 14:03:46 | Thaldena (Mahaweli Ganga) | 1.64 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-08 14:03:32 | Weraganthota (Mahaweli Ganga) | 1.45 | 🟢 Normal | 0.144 | 🔺 Rising |
| 2026-12-08 14:03:28 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.97 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-08 14:03:06 | Hanwella (Kelani Ganga) | 2.54 | 🟢 Normal | -0.050 |  |
| 2026-12-08 14:02:31 | Peradeniya (Mahaweli Ganga) | 3.70 | 🟢 Normal | 0.151 | 🔺 Rising |
| 2026-12-08 14:02:26 | Ellagawa (Kalu Ganga) | 5.38 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-08 14:02:25 | Thanthirimale (Malwathu Oya) | 3.83 | 🟢 Normal | 0.141 | 🔺 Rising |
| 2026-12-08 14:02:22 | Moragaswewa (Deduru Oya) | 5.81 | 🟡 Alert | 0.126 | 🔺 Rising |
| 2026-12-08 14:02:16 | Giriulla (Maha Oya) | 2.80 | 🟢 Normal | -0.020 |  |
| 2026-12-08 14:02:15 | Siyambalanduwa (Heda Oya) | 1.99 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-08 14:01:43 | Thalgahagoda (Nilwala Ganga) | 1.75 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 14:01:40 | Kuda Oya (Kirindi Oya) | 1.75 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-08 14:00:15 | Nagalagam Street (Kelani Ganga) | 0.59 | 🟢 Normal | 0.061 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 14:04:17 | Manampitiya (Mahaweli Ganga) | 5.18 | 🟠 Minor Flood | 0.026 | 🔺 Rising |
| 2026-12-08 14:01:43 | Thalgahagoda (Nilwala Ganga) | 1.75 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 14:02:22 | Moragaswewa (Deduru Oya) | 5.81 | 🟡 Alert | 0.126 | 🔺 Rising |
| 2026-12-08 14:19:05 | Horowpothana (Yan Oya) | 6.99 | 🟡 Alert | 0.026 | 🔺 Rising |
| 2026-12-08 14:08:28 | Panadugama (Nilwala Ganga) | 5.11 | 🟡 Alert | 0.000 |  |
| 2026-12-08 14:07:33 | Padiyathalawa (Maduru Oya) | 3.00 | 🟢 Normal | 0.671 | 🔺 Rising |
| 2026-12-08 14:03:59 | Nakkala (Kumbukkan Oya) | 2.52 | 🟢 Normal | 0.312 | 🔺 Rising |
| 2026-12-08 14:02:31 | Peradeniya (Mahaweli Ganga) | 3.70 | 🟢 Normal | 0.151 | 🔺 Rising |
| 2026-12-08 14:03:32 | Weraganthota (Mahaweli Ganga) | 1.45 | 🟢 Normal | 0.144 | 🔺 Rising |
| 2026-12-08 14:02:25 | Thanthirimale (Malwathu Oya) | 3.83 | 🟢 Normal | 0.141 | 🔺 Rising |
| 2026-12-08 14:03:46 | Thaldena (Mahaweli Ganga) | 1.64 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-08 14:05:12 | Katharagama (Menik Ganga) | 1.05 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-08 14:02:15 | Siyambalanduwa (Heda Oya) | 1.99 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-08 14:04:21 | Nawalapitiya (Mahaweli Ganga) | 1.43 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-08 14:04:27 | Putupaula (Kalu Ganga) | 0.66 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-08 14:00:15 | Nagalagam Street (Kelani Ganga) | 0.59 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-08 14:13:37 | Galgamuwa (Mee Oya) | 4.69 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-08 14:04:56 | Wellawaya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-08 14:04:45 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-08 14:08:10 | Holombuwa (Kelani Ganga) | 1.30 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-08 14:03:28 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.97 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-08 14:09:57 | Deraniyagala (Kelani Ganga) | 0.74 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-08 14:08:06 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-08 14:02:26 | Ellagawa (Kalu Ganga) | 5.38 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-08 14:04:37 | Pitabeddara (Nilwala Ganga) | 1.64 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-08 14:01:40 | Kuda Oya (Kirindi Oya) | 1.75 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-08 14:06:14 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 14:04:22 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-08 14:11:38 | Yaka Wewa (Ma Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-08 14:09:51 | Moraketiya (Walawe Ganga) | 1.98 | 🟢 Normal | 0.000 |  |
| 2026-12-08 14:04:15 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-08 14:09:40 | Magura (Kalu Ganga) | 1.78 | 🟢 Normal | -0.009 |  |
| 2026-12-08 14:02:16 | Giriulla (Maha Oya) | 2.80 | 🟢 Normal | -0.020 |  |
| 2026-12-08 13:03:44 | Rathnapura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.020 |  |
| 2026-12-08 14:14:05 | Dunamale (Aththanagalu Oya) | 1.97 | 🟢 Normal | -0.026 |  |
| 2026-12-08 14:09:51 | Badalgama (Maha Oya) | 3.80 | 🟢 Normal | -0.028 |  |
| 2026-12-08 14:05:02 | Baddegama (Gin Ganga) | 1.95 | 🟢 Normal | -0.032 |  |
| 2026-12-08 14:07:51 | Glencourse (Kelani Ganga) | 10.51 | 🟢 Normal | -0.047 |  |
| 2026-12-08 14:03:06 | Hanwella (Kelani Ganga) | 2.54 | 🟢 Normal | -0.050 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)