# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--11_07:28:25-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,380 measurements** from **39** stations.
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
| 2026-12-11 07:28:25 | Magura (Kalu Ganga) | 1.55 | 🟢 Normal | -0.021 |  |
| 2026-12-11 07:20:48 | Panadugama (Nilwala Ganga) | 3.68 | 🟢 Normal | -0.016 |  |
| 2026-12-11 07:16:17 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:14:43 | Holombuwa (Kelani Ganga) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:13:57 | Horowpothana (Yan Oya) | 2.98 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:10:54 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:09:44 | Glencourse (Kelani Ganga) | 10.02 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:09:13 | Badalgama (Maha Oya) | 3.31 | 🟢 Normal | -0.018 |  |
| 2026-12-11 07:09:12 | Thaldena (Mahaweli Ganga) | 1.12 | 🟢 Normal | -0.018 |  |
| 2026-12-11 07:09:07 | Peradeniya (Mahaweli Ganga) | 2.92 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-11 07:08:39 | Galgamuwa (Mee Oya) | 2.00 | 🟢 Normal | -0.031 |  |
| 2026-12-11 07:08:23 | Thalgahagoda (Nilwala Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:06:59 | Rathnapura (Kalu Ganga) | 1.57 | 🟢 Normal | -0.011 |  |
| 2026-12-11 07:06:25 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | -0.020 |  |
| 2026-12-11 07:05:26 | Moragaswewa (Deduru Oya) | 3.57 | 🟢 Normal | -0.102 |  |
| 2026-12-11 07:04:41 | Putupaula (Kalu Ganga) | 0.71 | 🟢 Normal | -0.114 |  |
| 2026-12-11 07:04:11 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | -0.011 |  |
| 2026-12-11 07:04:06 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:04:02 | Thawalama (Gin Ganga) | 1.58 | 🟢 Normal | -0.010 |  |
| 2026-12-11 07:04:01 | Baddegama (Gin Ganga) | 1.37 | 🟢 Normal | -0.012 |  |
| 2026-12-11 07:03:57 | Giriulla (Maha Oya) | 2.15 | 🟢 Normal | -0.020 |  |
| 2026-12-11 07:03:54 | Katharagama (Menik Ganga) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:03:39 | Hanwella (Kelani Ganga) | 1.85 | 🟢 Normal | -0.043 |  |
| 2026-12-11 07:03:35 | Nawalapitiya (Mahaweli Ganga) | 1.30 | 🟢 Normal | -0.010 |  |
| 2026-12-11 07:03:28 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:03:25 | Ellagawa (Kalu Ganga) | 5.15 | 🟢 Normal | -0.010 |  |
| 2026-12-11 07:03:17 | Dunamale (Aththanagalu Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:03:00 | Kithulgala (Kelani Ganga) | 1.63 | 🟢 Normal | -0.019 |  |
| 2026-12-11 07:02:59 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:02:42 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | -0.017 |  |
| 2026-12-11 07:02:42 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.36 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:02:26 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:02:11 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.100 |  |
| 2026-12-11 07:01:12 | Manampitiya (Mahaweli Ganga) | 4.08 | 🟡 Alert | -0.041 |  |
| 2026-12-11 07:01:11 | Thanthirimale (Malwathu Oya) | 7.20 | 🟠 Minor Flood | 0.035 | 🔺 Rising |
| 2026-12-11 07:01:10 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | -0.020 |  |
| 2026-12-11 07:00:47 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:00:09 | Nakkala (Kumbukkan Oya) | 1.74 | 🟢 Normal | -0.011 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 07:01:11 | Thanthirimale (Malwathu Oya) | 7.20 | 🟠 Minor Flood | 0.035 | 🔺 Rising |
| 2026-12-11 07:01:12 | Manampitiya (Mahaweli Ganga) | 4.08 | 🟡 Alert | -0.041 |  |
| 2026-12-11 07:09:07 | Peradeniya (Mahaweli Ganga) | 2.92 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-11 07:13:57 | Horowpothana (Yan Oya) | 2.98 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:16:17 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:02:59 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:02:26 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:04:06 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:09:44 | Glencourse (Kelani Ganga) | 10.02 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:00:47 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:03:28 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:03:17 | Dunamale (Aththanagalu Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:03:54 | Katharagama (Menik Ganga) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:14:43 | Holombuwa (Kelani Ganga) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:10:54 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:08:23 | Thalgahagoda (Nilwala Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:02:42 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.36 | 🟢 Normal | 0.000 |  |
| 2026-12-11 07:03:35 | Nawalapitiya (Mahaweli Ganga) | 1.30 | 🟢 Normal | -0.010 |  |
| 2026-12-11 07:03:25 | Ellagawa (Kalu Ganga) | 5.15 | 🟢 Normal | -0.010 |  |
| 2026-12-11 07:04:02 | Thawalama (Gin Ganga) | 1.58 | 🟢 Normal | -0.010 |  |
| 2026-12-11 07:00:09 | Nakkala (Kumbukkan Oya) | 1.74 | 🟢 Normal | -0.011 |  |
| 2026-12-11 07:04:11 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | -0.011 |  |
| 2026-12-11 07:06:59 | Rathnapura (Kalu Ganga) | 1.57 | 🟢 Normal | -0.011 |  |
| 2026-12-11 07:04:01 | Baddegama (Gin Ganga) | 1.37 | 🟢 Normal | -0.012 |  |
| 2026-12-11 07:20:48 | Panadugama (Nilwala Ganga) | 3.68 | 🟢 Normal | -0.016 |  |
| 2026-12-11 07:02:42 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | -0.017 |  |
| 2026-12-11 07:09:12 | Thaldena (Mahaweli Ganga) | 1.12 | 🟢 Normal | -0.018 |  |
| 2026-12-11 07:09:13 | Badalgama (Maha Oya) | 3.31 | 🟢 Normal | -0.018 |  |
| 2026-12-11 07:03:00 | Kithulgala (Kelani Ganga) | 1.63 | 🟢 Normal | -0.019 |  |
| 2026-12-11 07:03:57 | Giriulla (Maha Oya) | 2.15 | 🟢 Normal | -0.020 |  |
| 2026-12-11 07:01:10 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | -0.020 |  |
| 2026-12-11 07:06:25 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | -0.020 |  |
| 2026-12-11 07:28:25 | Magura (Kalu Ganga) | 1.55 | 🟢 Normal | -0.021 |  |
| 2026-12-11 07:08:39 | Galgamuwa (Mee Oya) | 2.00 | 🟢 Normal | -0.031 |  |
| 2026-12-11 07:03:39 | Hanwella (Kelani Ganga) | 1.85 | 🟢 Normal | -0.043 |  |
| 2026-12-11 07:02:11 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.100 |  |
| 2026-12-11 07:05:26 | Moragaswewa (Deduru Oya) | 3.57 | 🟢 Normal | -0.102 |  |
| 2026-12-11 07:04:41 | Putupaula (Kalu Ganga) | 0.71 | 🟢 Normal | -0.114 |  |
| 2026-12-10 13:04:00 | Weraganthota (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.203 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)