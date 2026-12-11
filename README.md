# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--11_21:13:56-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,921 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thanthirimale — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 21:13:56 | Moraketiya (Walawe Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:12:52 | Panadugama (Nilwala Ganga) | 3.55 | 🟢 Normal | -1.122 |  |
| 2026-12-11 21:09:22 | Moragaswewa (Deduru Oya) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:09:20 | Baddegama (Gin Ganga) | 1.21 | 🟢 Normal | -0.018 |  |
| 2026-12-11 21:08:25 | Magura (Kalu Ganga) | 1.44 | 🟢 Normal | -0.009 |  |
| 2026-12-11 21:07:57 | Moraketiya (Walawe Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:06:19 | Thawalama (Gin Ganga) | 1.86 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-11 21:05:48 | Padiyathalawa (Maduru Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-11 21:05:45 | Thalgahagoda (Nilwala Ganga) | 0.89 | 🟢 Normal | -0.028 |  |
| 2026-12-11 21:05:44 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:05:14 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.048 |  |
| 2026-12-11 21:05:09 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:05:02 | Holombuwa (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:04:25 | Glencourse (Kelani Ganga) | 9.73 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:04:23 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:04:12 | Giriulla (Maha Oya) | 1.94 | 🟢 Normal | -0.010 |  |
| 2026-12-11 21:04:12 | Hanwella (Kelani Ganga) | 1.58 | 🟢 Normal | -0.031 |  |
| 2026-12-11 21:03:53 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.294 |  |
| 2026-12-11 21:03:53 | Moragaswewa (Deduru Oya) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:03:28 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:03:12 | Thaldena (Mahaweli Ganga) | 1.01 | 🟢 Normal | -0.020 |  |
| 2026-12-11 21:03:11 | Dunamale (Aththanagalu Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:02:33 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:02:31 | Manampitiya (Mahaweli Ganga) | 3.60 | 🟡 Alert | -0.019 |  |
| 2026-12-11 21:02:22 | Badalgama (Maha Oya) | 3.12 | 🟢 Normal | -0.021 |  |
| 2026-12-11 21:02:17 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:02:12 | Wellawaya (Kirindi Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:02:08 | Rathnapura (Kalu Ganga) | 1.46 | 🟢 Normal | -0.020 |  |
| 2026-12-11 21:02:07 | Katharagama (Menik Ganga) | 1.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 21:02:03 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.24 | 🟢 Normal | -0.010 |  |
| 2026-12-11 21:01:46 | Nagalagam Street (Kelani Ganga) | 0.18 | 🟢 Normal | -0.061 |  |
| 2026-12-11 21:01:32 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:01:32 | Ellagawa (Kalu Ganga) | 4.97 | 🟢 Normal | -0.010 |  |
| 2026-12-11 21:01:26 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | -0.045 |  |
| 2026-12-11 21:01:07 | Peradeniya (Mahaweli Ganga) | 3.38 | 🟢 Normal | -0.021 |  |
| 2026-12-11 21:01:06 | Panadugama (Nilwala Ganga) | 3.77 | 🟢 Normal | -1.122 |  |
| 2026-12-11 21:00:56 | Siyambalanduwa (Heda Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:00:16 | Pitabeddara (Nilwala Ganga) | 1.11 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 18:00:40 | Thanthirimale (Malwathu Oya) | 7.07 | 🟠 Minor Flood | -0.021 |  |
| 2026-12-11 21:02:31 | Manampitiya (Mahaweli Ganga) | 3.60 | 🟡 Alert | -0.019 |  |
| 2026-12-11 21:06:19 | Thawalama (Gin Ganga) | 1.86 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-11 21:02:07 | Katharagama (Menik Ganga) | 1.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 21:02:12 | Wellawaya (Kirindi Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:09:22 | Moragaswewa (Deduru Oya) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:05:44 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:01:32 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:03:28 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:02:33 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:04:25 | Glencourse (Kelani Ganga) | 9.73 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:13:56 | Moraketiya (Walawe Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:00:56 | Siyambalanduwa (Heda Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:03:11 | Dunamale (Aththanagalu Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:05:02 | Holombuwa (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:05:09 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:04:23 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:02:17 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-11 21:08:25 | Magura (Kalu Ganga) | 1.44 | 🟢 Normal | -0.009 |  |
| 2026-12-11 21:05:48 | Padiyathalawa (Maduru Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-11 20:00:37 | Nakkala (Kumbukkan Oya) | 1.61 | 🟢 Normal | -0.010 |  |
| 2026-12-11 21:04:12 | Giriulla (Maha Oya) | 1.94 | 🟢 Normal | -0.010 |  |
| 2026-12-11 21:01:32 | Ellagawa (Kalu Ganga) | 4.97 | 🟢 Normal | -0.010 |  |
| 2026-12-11 21:02:03 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.24 | 🟢 Normal | -0.010 |  |
| 2026-12-11 21:00:16 | Pitabeddara (Nilwala Ganga) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-11 21:09:20 | Baddegama (Gin Ganga) | 1.21 | 🟢 Normal | -0.018 |  |
| 2026-12-11 21:02:08 | Rathnapura (Kalu Ganga) | 1.46 | 🟢 Normal | -0.020 |  |
| 2026-12-11 21:03:12 | Thaldena (Mahaweli Ganga) | 1.01 | 🟢 Normal | -0.020 |  |
| 2026-12-11 21:02:22 | Badalgama (Maha Oya) | 3.12 | 🟢 Normal | -0.021 |  |
| 2026-12-11 21:01:07 | Peradeniya (Mahaweli Ganga) | 3.38 | 🟢 Normal | -0.021 |  |
| 2026-12-11 21:05:45 | Thalgahagoda (Nilwala Ganga) | 0.89 | 🟢 Normal | -0.028 |  |
| 2026-12-11 21:04:12 | Hanwella (Kelani Ganga) | 1.58 | 🟢 Normal | -0.031 |  |
| 2026-12-11 21:01:26 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | -0.045 |  |
| 2026-12-11 21:05:14 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.048 |  |
| 2026-12-11 18:01:42 | Weraganthota (Mahaweli Ganga) | -0.24 | 🟢 Normal | -0.049 |  |
| 2026-12-11 18:02:53 | Galgamuwa (Mee Oya) | 1.68 | 🟢 Normal | -0.054 |  |
| 2026-12-11 21:01:46 | Nagalagam Street (Kelani Ganga) | 0.18 | 🟢 Normal | -0.061 |  |
| 2026-12-11 21:03:53 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.294 |  |
| 2026-12-11 21:12:52 | Panadugama (Nilwala Ganga) | 3.55 | 🟢 Normal | -1.122 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)