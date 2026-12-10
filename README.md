# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--10_18:32:29-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,918 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 18:32:29 | Thalgahagoda (Nilwala Ganga) | 1.22 | 🟢 Normal | -0.023 |  |
| 2026-12-10 18:06:42 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:06:32 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.086 |  |
| 2026-12-10 18:06:31 | Galgamuwa (Mee Oya) | 2.40 | 🟢 Normal | -0.057 |  |
| 2026-12-10 18:06:06 | Manampitiya (Mahaweli Ganga) | 5.03 | 🟠 Minor Flood | -0.086 |  |
| 2026-12-10 18:05:13 | Urawa (Nilwala Ganga) | 0.86 | 🟢 Normal | -0.010 |  |
| 2026-12-10 18:04:58 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-10 18:04:57 | Katharagama (Menik Ganga) | 1.53 | 🟢 Normal | -0.010 |  |
| 2026-12-10 18:04:57 | Thanthirimale (Malwathu Oya) | 6.75 | 🟡 Alert | 0.087 | 🔺 Rising |
| 2026-12-10 18:04:39 | Peradeniya (Mahaweli Ganga) | 3.10 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:04:11 | Pitabeddara (Nilwala Ganga) | 1.23 | 🟢 Normal | -0.023 |  |
| 2026-12-10 18:03:39 | Moragaswewa (Deduru Oya) | 4.42 | 🟢 Normal | -0.021 |  |
| 2026-12-10 18:03:35 | Horowpothana (Yan Oya) | 4.10 | 🟢 Normal | -0.164 |  |
| 2026-12-10 18:03:33 | Thaldena (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 18:03:18 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:03:11 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:02:37 | Nakkala (Kumbukkan Oya) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:02:32 | Panadugama (Nilwala Ganga) | 3.86 | 🟢 Normal | -0.027 |  |
| 2026-12-10 18:02:31 | Hanwella (Kelani Ganga) | 2.05 | 🟢 Normal | -0.020 |  |
| 2026-12-10 18:02:23 | Kithulgala (Kelani Ganga) | 1.86 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-10 18:02:14 | Glencourse (Kelani Ganga) | 10.24 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:02:13 | Nakkala (Kumbukkan Oya) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:02:13 | Rathnapura (Kalu Ganga) | 1.70 | 🟢 Normal | -0.024 |  |
| 2026-12-10 18:02:11 | Badalgama (Maha Oya) | 3.73 | 🟢 Normal | -0.044 |  |
| 2026-12-10 18:02:10 | Magura (Kalu Ganga) | 1.58 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-10 18:02:08 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.26 | 🟢 Normal | -0.023 |  |
| 2026-12-10 18:02:02 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:01:59 | Ellagawa (Kalu Ganga) | 5.38 | 🟢 Normal | -0.040 |  |
| 2026-12-10 18:01:55 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:01:54 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:01:53 | Nawalapitiya (Mahaweli Ganga) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-10 18:01:44 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:01:36 | Giriulla (Maha Oya) | 2.60 | 🟢 Normal | -0.050 |  |
| 2026-12-10 18:01:32 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:00:56 | Putupaula (Kalu Ganga) | 0.72 | 🟢 Normal | -0.072 |  |
| 2026-12-10 18:00:19 | Kuda Oya (Kirindi Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:00:18 | Wellawaya (Kirindi Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:00:08 | Siyambalanduwa (Heda Oya) | 1.43 | 🟢 Normal | -0.040 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 18:06:06 | Manampitiya (Mahaweli Ganga) | 5.03 | 🟠 Minor Flood | -0.086 |  |
| 2026-12-10 18:04:57 | Thanthirimale (Malwathu Oya) | 6.75 | 🟡 Alert | 0.087 | 🔺 Rising |
| 2026-12-10 18:02:10 | Magura (Kalu Ganga) | 1.58 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-10 18:02:23 | Kithulgala (Kelani Ganga) | 1.86 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-10 18:03:33 | Thaldena (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 18:00:18 | Wellawaya (Kirindi Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:02:37 | Nakkala (Kumbukkan Oya) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:03:11 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:03:18 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:01:54 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:01:44 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:06:42 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:02:14 | Glencourse (Kelani Ganga) | 10.24 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:01:55 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:02:02 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:01:32 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:04:39 | Peradeniya (Mahaweli Ganga) | 3.10 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:00:19 | Kuda Oya (Kirindi Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:04:58 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-10 18:01:53 | Nawalapitiya (Mahaweli Ganga) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-10 18:04:57 | Katharagama (Menik Ganga) | 1.53 | 🟢 Normal | -0.010 |  |
| 2026-12-10 18:05:13 | Urawa (Nilwala Ganga) | 0.86 | 🟢 Normal | -0.010 |  |
| 2026-12-10 18:02:31 | Hanwella (Kelani Ganga) | 2.05 | 🟢 Normal | -0.020 |  |
| 2026-12-10 18:03:39 | Moragaswewa (Deduru Oya) | 4.42 | 🟢 Normal | -0.021 |  |
| 2026-12-10 18:02:08 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.26 | 🟢 Normal | -0.023 |  |
| 2026-12-10 18:04:11 | Pitabeddara (Nilwala Ganga) | 1.23 | 🟢 Normal | -0.023 |  |
| 2026-12-10 18:32:29 | Thalgahagoda (Nilwala Ganga) | 1.22 | 🟢 Normal | -0.023 |  |
| 2026-12-10 18:02:13 | Rathnapura (Kalu Ganga) | 1.70 | 🟢 Normal | -0.024 |  |
| 2026-12-10 18:02:32 | Panadugama (Nilwala Ganga) | 3.86 | 🟢 Normal | -0.027 |  |
| 2026-12-10 18:01:59 | Ellagawa (Kalu Ganga) | 5.38 | 🟢 Normal | -0.040 |  |
| 2026-12-10 18:00:08 | Siyambalanduwa (Heda Oya) | 1.43 | 🟢 Normal | -0.040 |  |
| 2026-12-10 18:02:11 | Badalgama (Maha Oya) | 3.73 | 🟢 Normal | -0.044 |  |
| 2026-12-10 18:01:36 | Giriulla (Maha Oya) | 2.60 | 🟢 Normal | -0.050 |  |
| 2026-12-10 18:06:31 | Galgamuwa (Mee Oya) | 2.40 | 🟢 Normal | -0.057 |  |
| 2026-12-10 17:18:49 | Dunamale (Aththanagalu Oya) | 1.84 | 🟢 Normal | -0.065 |  |
| 2026-12-10 18:00:56 | Putupaula (Kalu Ganga) | 0.72 | 🟢 Normal | -0.072 |  |
| 2026-12-10 18:06:32 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.086 |  |
| 2026-12-10 18:03:35 | Horowpothana (Yan Oya) | 4.10 | 🟢 Normal | -0.164 |  |
| 2026-12-10 13:04:00 | Weraganthota (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.203 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)