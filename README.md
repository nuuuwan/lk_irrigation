# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--10_20:21:11-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,991 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 20:21:11 | Panadugama (Nilwala Ganga) | 3.83 | 🟢 Normal | -0.008 |  |
| 2026-12-10 20:21:06 | Moragaswewa (Deduru Oya) | 4.36 | 🟢 Normal | -0.085 |  |
| 2026-12-10 20:14:27 | Horowpothana (Yan Oya) | 3.77 | 🟢 Normal | -0.153 |  |
| 2026-12-10 20:14:03 | Moragaswewa (Deduru Oya) | 4.37 | 🟢 Normal | -0.085 |  |
| 2026-12-10 20:12:42 | Pitabeddara (Nilwala Ganga) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:12:07 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.21 | 🟢 Normal | -0.027 |  |
| 2026-12-10 20:09:59 | Rathnapura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.020 |  |
| 2026-12-10 20:09:28 | Urawa (Nilwala Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:09:14 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:08:58 | Baddegama (Gin Ganga) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-10 20:08:52 | Holombuwa (Kelani Ganga) | 0.96 | 🟢 Normal | -0.020 |  |
| 2026-12-10 20:08:40 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:07:43 | Magura (Kalu Ganga) | 1.69 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-10 20:06:56 | Putupaula (Kalu Ganga) | 0.62 | 🟢 Normal | -0.030 |  |
| 2026-12-10 20:06:45 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.045 |  |
| 2026-12-10 20:06:24 | Katharagama (Menik Ganga) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:05:54 | Deraniyagala (Kelani Ganga) | 0.69 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 20:05:34 | Badalgama (Maha Oya) | 3.67 | 🟢 Normal | -0.030 |  |
| 2026-12-10 20:04:59 | Wellawaya (Kirindi Oya) | 1.16 | 🟢 Normal | -0.009 |  |
| 2026-12-10 20:04:46 | Thawalama (Gin Ganga) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:04:17 | Manampitiya (Mahaweli Ganga) | 4.90 | 🟠 Minor Flood | -0.066 |  |
| 2026-12-10 20:03:55 | Giriulla (Maha Oya) | 2.55 | 🟢 Normal | -0.050 |  |
| 2026-12-10 20:03:46 | Norwood (Kelani Ganga) | 0.88 | 🟢 Normal | -0.011 |  |
| 2026-12-10 20:03:43 | Hanwella (Kelani Ganga) | 1.99 | 🟢 Normal | -0.031 |  |
| 2026-12-10 20:03:41 | Kuda Oya (Kirindi Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:03:33 | Siyambalanduwa (Heda Oya) | 1.38 | 🟢 Normal | -0.020 |  |
| 2026-12-10 20:02:57 | Dunamale (Aththanagalu Oya) | 1.70 | 🟢 Normal | -0.041 |  |
| 2026-12-10 20:02:37 | Thaldena (Mahaweli Ganga) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-10 20:02:27 | Peradeniya (Mahaweli Ganga) | 3.08 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:02:25 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:02:00 | Kithulgala (Kelani Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:01:44 | Nakkala (Kumbukkan Oya) | 1.90 | 🟢 Normal | -0.020 |  |
| 2026-12-10 20:01:30 | Nawalapitiya (Mahaweli Ganga) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:01:29 | Ellagawa (Kalu Ganga) | 5.32 | 🟢 Normal | -0.030 |  |
| 2026-12-10 20:01:27 | Glencourse (Kelani Ganga) | 10.15 | 🟢 Normal | -0.061 |  |
| 2026-12-10 20:01:15 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:00:48 | Thalgahagoda (Nilwala Ganga) | 1.18 | 🟢 Normal | -0.021 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 20:04:17 | Manampitiya (Mahaweli Ganga) | 4.90 | 🟠 Minor Flood | -0.066 |  |
| 2026-12-10 18:04:57 | Thanthirimale (Malwathu Oya) | 6.75 | 🟡 Alert | 0.087 | 🔺 Rising |
| 2026-12-10 20:07:43 | Magura (Kalu Ganga) | 1.69 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-10 20:05:54 | Deraniyagala (Kelani Ganga) | 0.69 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 20:02:00 | Kithulgala (Kelani Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:01:30 | Nawalapitiya (Mahaweli Ganga) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:02:25 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:12:42 | Pitabeddara (Nilwala Ganga) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:08:40 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:01:15 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:06:24 | Katharagama (Menik Ganga) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:04:46 | Thawalama (Gin Ganga) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:02:27 | Peradeniya (Mahaweli Ganga) | 3.08 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:09:28 | Urawa (Nilwala Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:03:41 | Kuda Oya (Kirindi Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:09:14 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-10 20:21:11 | Panadugama (Nilwala Ganga) | 3.83 | 🟢 Normal | -0.008 |  |
| 2026-12-10 20:04:59 | Wellawaya (Kirindi Oya) | 1.16 | 🟢 Normal | -0.009 |  |
| 2026-12-10 20:02:37 | Thaldena (Mahaweli Ganga) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-10 20:08:58 | Baddegama (Gin Ganga) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-10 20:03:46 | Norwood (Kelani Ganga) | 0.88 | 🟢 Normal | -0.011 |  |
| 2026-12-10 20:08:52 | Holombuwa (Kelani Ganga) | 0.96 | 🟢 Normal | -0.020 |  |
| 2026-12-10 20:03:33 | Siyambalanduwa (Heda Oya) | 1.38 | 🟢 Normal | -0.020 |  |
| 2026-12-10 20:09:59 | Rathnapura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.020 |  |
| 2026-12-10 20:01:44 | Nakkala (Kumbukkan Oya) | 1.90 | 🟢 Normal | -0.020 |  |
| 2026-12-10 20:00:48 | Thalgahagoda (Nilwala Ganga) | 1.18 | 🟢 Normal | -0.021 |  |
| 2026-12-10 20:12:07 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.21 | 🟢 Normal | -0.027 |  |
| 2026-12-10 20:06:56 | Putupaula (Kalu Ganga) | 0.62 | 🟢 Normal | -0.030 |  |
| 2026-12-10 20:01:29 | Ellagawa (Kalu Ganga) | 5.32 | 🟢 Normal | -0.030 |  |
| 2026-12-10 20:05:34 | Badalgama (Maha Oya) | 3.67 | 🟢 Normal | -0.030 |  |
| 2026-12-10 20:03:43 | Hanwella (Kelani Ganga) | 1.99 | 🟢 Normal | -0.031 |  |
| 2026-12-10 20:02:57 | Dunamale (Aththanagalu Oya) | 1.70 | 🟢 Normal | -0.041 |  |
| 2026-12-10 20:06:45 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.045 |  |
| 2026-12-10 20:03:55 | Giriulla (Maha Oya) | 2.55 | 🟢 Normal | -0.050 |  |
| 2026-12-10 18:06:31 | Galgamuwa (Mee Oya) | 2.40 | 🟢 Normal | -0.057 |  |
| 2026-12-10 20:01:27 | Glencourse (Kelani Ganga) | 10.15 | 🟢 Normal | -0.061 |  |
| 2026-12-10 20:21:06 | Moragaswewa (Deduru Oya) | 4.36 | 🟢 Normal | -0.085 |  |
| 2026-12-10 20:14:27 | Horowpothana (Yan Oya) | 3.77 | 🟢 Normal | -0.153 |  |
| 2026-12-10 13:04:00 | Weraganthota (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.203 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)