# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--31_09:03:47-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **357,373 measurements** from **39** stations.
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
| 2026-12-31 09:03:47 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-31 09:03:25 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.093 |  |
| 2026-12-31 09:03:24 | Hanwella (Kelani Ganga) | 1.10 | 🟢 Normal | -0.030 |  |
| 2026-12-31 09:02:59 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:02:58 | Ellagawa (Kalu Ganga) | 5.49 | 🟢 Normal | -0.039 |  |
| 2026-12-31 09:02:56 | Peradeniya (Mahaweli Ganga) | 1.90 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-31 09:02:53 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | -0.019 |  |
| 2026-12-31 09:02:49 | Moragaswewa (Deduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:02:47 | Giriulla (Maha Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:02:40 | Urawa (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:02:39 | Kithulgala (Kelani Ganga) | 1.20 | 🟢 Normal | -0.347 |  |
| 2026-12-31 09:02:39 | Glencourse (Kelani Ganga) | 9.24 | 🟢 Normal | -0.072 |  |
| 2026-12-31 09:02:31 | Badalgama (Maha Oya) | 2.33 | 🟢 Normal | -0.010 |  |
| 2026-12-31 09:02:31 | Wellawaya (Kirindi Oya) | 1.40 | 🟢 Normal | -0.145 |  |
| 2026-12-31 09:02:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.05 | 🟢 Normal | -0.063 |  |
| 2026-12-31 09:02:08 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:01:54 | Thanthirimale (Malwathu Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:01:43 | Thaldena (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-31 09:01:42 | Weraganthota (Mahaweli Ganga) | -0.76 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-31 09:01:36 | Manampitiya (Mahaweli Ganga) | 3.06 | 🟡 Alert | -0.040 |  |
| 2026-12-31 09:01:24 | Dunamale (Aththanagalu Oya) | 1.00 | 🟢 Normal | -0.011 |  |
| 2026-12-31 09:01:18 | Moraketiya (Walawe Ganga) | 2.71 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:00:28 | Siyambalanduwa (Heda Oya) | 1.59 | 🟢 Normal | -0.031 |  |
| 2026-12-31 08:41:25 | Padiyathalawa (Maduru Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-31 08:31:39 | Urawa (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 09:01:36 | Manampitiya (Mahaweli Ganga) | 3.06 | 🟡 Alert | -0.040 |  |
| 2026-12-31 08:00:56 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-31 09:02:56 | Peradeniya (Mahaweli Ganga) | 1.90 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-31 08:05:02 | Thalgahagoda (Nilwala Ganga) | 0.48 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-31 09:01:42 | Weraganthota (Mahaweli Ganga) | -0.76 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-31 09:01:43 | Thaldena (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-31 08:05:53 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-31 09:02:49 | Moragaswewa (Deduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:02:08 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-31 08:01:30 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:02:47 | Giriulla (Maha Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:02:59 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-31 08:41:25 | Padiyathalawa (Maduru Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:01:18 | Moraketiya (Walawe Ganga) | 2.71 | 🟢 Normal | 0.000 |  |
| 2026-12-31 08:02:26 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-31 08:06:06 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:01:54 | Thanthirimale (Malwathu Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:02:40 | Urawa (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-31 08:05:32 | Thanamalwila (Kirindi Oya) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:02:31 | Badalgama (Maha Oya) | 2.33 | 🟢 Normal | -0.010 |  |
| 2026-12-31 09:03:47 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-31 09:01:24 | Dunamale (Aththanagalu Oya) | 1.00 | 🟢 Normal | -0.011 |  |
| 2026-12-31 08:23:23 | Panadugama (Nilwala Ganga) | 3.30 | 🟢 Normal | -0.015 |  |
| 2026-12-31 09:02:53 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | -0.019 |  |
| 2026-12-31 08:06:03 | Horowpothana (Yan Oya) | 3.08 | 🟢 Normal | -0.020 |  |
| 2026-12-31 09:03:24 | Hanwella (Kelani Ganga) | 1.10 | 🟢 Normal | -0.030 |  |
| 2026-12-31 08:07:17 | Putupaula (Kalu Ganga) | 0.86 | 🟢 Normal | -0.030 |  |
| 2026-12-31 09:00:28 | Siyambalanduwa (Heda Oya) | 1.59 | 🟢 Normal | -0.031 |  |
| 2026-12-31 09:02:58 | Ellagawa (Kalu Ganga) | 5.49 | 🟢 Normal | -0.039 |  |
| 2026-12-31 08:01:00 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | -0.041 |  |
| 2026-12-31 08:10:11 | Magura (Kalu Ganga) | 2.11 | 🟢 Normal | -0.047 |  |
| 2026-12-31 08:13:56 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | -0.054 |  |
| 2026-12-31 08:03:00 | Thawalama (Gin Ganga) | 1.81 | 🟢 Normal | -0.060 |  |
| 2026-12-31 09:02:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.05 | 🟢 Normal | -0.063 |  |
| 2026-12-31 09:02:39 | Glencourse (Kelani Ganga) | 9.24 | 🟢 Normal | -0.072 |  |
| 2026-12-31 08:05:48 | Rathnapura (Kalu Ganga) | 1.84 | 🟢 Normal | -0.078 |  |
| 2026-12-31 09:03:25 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.093 |  |
| 2026-12-31 09:02:31 | Wellawaya (Kirindi Oya) | 1.40 | 🟢 Normal | -0.145 |  |
| 2026-12-31 09:02:39 | Kithulgala (Kelani Ganga) | 1.20 | 🟢 Normal | -0.347 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)