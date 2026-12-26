# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--26_08:03:11-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,854 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **15** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 08:03:11 | Hanwella (Kelani Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:03:07 | Badalgama (Maha Oya) | 2.43 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:02:31 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:02:31 | Padiyathalawa (Maduru Oya) | 1.90 | 🟢 Normal | -0.098 |  |
| 2026-12-26 08:02:28 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-26 08:02:14 | Peradeniya (Mahaweli Ganga) | 1.93 | 🟢 Normal | -0.020 |  |
| 2026-12-26 08:01:59 | Nakkala (Kumbukkan Oya) | 1.81 | 🟢 Normal | -0.020 |  |
| 2026-12-26 08:01:56 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | -0.052 |  |
| 2026-12-26 08:01:48 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 08:01:47 | Ellagawa (Kalu Ganga) | 5.34 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-26 08:01:26 | Galgamuwa (Mee Oya) | 0.26 | 🟢 Normal | -0.011 |  |
| 2026-12-26 08:01:08 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:01:08 | Moragaswewa (Deduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:00:53 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | -0.024 |  |
| 2026-12-26 08:00:38 | Thanthirimale (Malwathu Oya) | 1.15 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 07:03:39 | Manampitiya (Mahaweli Ganga) | 3.90 | 🟡 Alert | 0.109 | 🔺 Rising |
| 2026-12-26 07:04:41 | Kithulgala (Kelani Ganga) | 1.59 | 🟢 Normal | 0.393 | 🔺 Rising |
| 2026-12-26 06:06:24 | Thaldena (Mahaweli Ganga) | 1.10 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-26 08:01:47 | Ellagawa (Kalu Ganga) | 5.34 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-26 07:13:44 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.70 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-26 07:24:01 | Panadugama (Nilwala Ganga) | 4.21 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-26 07:00:53 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-26 08:02:28 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-26 07:00:33 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 08:01:48 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 07:17:04 | Baddegama (Gin Ganga) | 2.21 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-26 08:01:08 | Moragaswewa (Deduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-26 07:01:47 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:02:31 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-26 07:08:29 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:03:11 | Hanwella (Kelani Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-26 07:03:55 | Dunamale (Aththanagalu Oya) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-26 07:05:25 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:03:07 | Badalgama (Maha Oya) | 2.43 | 🟢 Normal | 0.000 |  |
| 2026-12-26 07:02:57 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:00:38 | Thanthirimale (Malwathu Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:01:08 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 07:06:30 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | -0.009 |  |
| 2026-12-26 08:01:26 | Galgamuwa (Mee Oya) | 0.26 | 🟢 Normal | -0.011 |  |
| 2026-12-26 08:01:59 | Nakkala (Kumbukkan Oya) | 1.81 | 🟢 Normal | -0.020 |  |
| 2026-12-26 08:02:14 | Peradeniya (Mahaweli Ganga) | 1.93 | 🟢 Normal | -0.020 |  |
| 2026-12-26 08:00:53 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | -0.024 |  |
| 2026-12-26 07:06:26 | Glencourse (Kelani Ganga) | 9.22 | 🟢 Normal | -0.028 |  |
| 2026-12-26 07:08:31 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.034 |  |
| 2026-12-26 07:01:26 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | -0.040 |  |
| 2026-12-26 07:14:52 | Thawalama (Gin Ganga) | 1.85 | 🟢 Normal | -0.041 |  |
| 2026-12-26 08:01:56 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | -0.052 |  |
| 2026-12-26 07:03:52 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | -0.077 |  |
| 2026-12-26 07:01:38 | Rathnapura (Kalu Ganga) | 1.90 | 🟢 Normal | -0.079 |  |
| 2026-12-26 07:15:22 | Urawa (Nilwala Ganga) | 1.01 | 🟢 Normal | -0.097 |  |
| 2026-12-26 08:02:31 | Padiyathalawa (Maduru Oya) | 1.90 | 🟢 Normal | -0.098 |  |
| 2026-12-26 07:00:10 | Magura (Kalu Ganga) | 2.50 | 🟢 Normal | -0.101 |  |
| 2026-12-26 07:01:46 | Weraganthota (Mahaweli Ganga) | -1.12 | 🟢 Normal | -0.127 |  |
| 2026-12-26 07:03:39 | Siyambalanduwa (Heda Oya) | 3.05 | 🟢 Normal | -0.138 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)