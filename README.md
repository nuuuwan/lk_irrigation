# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_19:03:26-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,872 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **16** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 19:03:26 | Nakkala (Kumbukkan Oya) | 1.88 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-30 19:03:20 | Thaldena (Mahaweli Ganga) | 1.35 | 🟢 Normal | -0.071 |  |
| 2026-12-30 19:03:18 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 19:03:13 | Wellawaya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-30 19:03:02 | Magura (Kalu Ganga) | 2.00 | 🟢 Normal | 0.197 | 🔺 Rising |
| 2026-12-30 19:02:33 | Thalgahagoda (Nilwala Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-30 19:02:31 | Siyambalanduwa (Heda Oya) | 1.84 | 🟢 Normal | -0.031 |  |
| 2026-12-30 19:02:22 | Glencourse (Kelani Ganga) | 9.42 | 🟢 Normal | -0.082 |  |
| 2026-12-30 19:02:22 | Dunamale (Aththanagalu Oya) | 1.18 | 🟢 Normal | -0.020 |  |
| 2026-12-30 19:02:06 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-30 19:01:42 | Thalgahagoda (Nilwala Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-30 19:01:39 | Kuda Oya (Kirindi Oya) | 1.76 | 🟢 Normal | -0.020 |  |
| 2026-12-30 19:01:27 | Moraketiya (Walawe Ganga) | 3.75 | 🟡 Alert | 0.000 |  |
| 2026-12-30 19:01:16 | Ellagawa (Kalu Ganga) | 5.44 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-30 19:01:10 | Thanamalwila (Kirindi Oya) | 1.90 | 🟢 Normal | -0.020 |  |
| 2026-12-30 19:00:53 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 19:01:27 | Moraketiya (Walawe Ganga) | 3.75 | 🟡 Alert | 0.000 |  |
| 2026-12-30 18:13:45 | Manampitiya (Mahaweli Ganga) | 3.57 | 🟡 Alert | 0.000 |  |
| 2026-12-30 18:04:11 | Thawalama (Gin Ganga) | 1.94 | 🟢 Normal | 0.379 | 🔺 Rising |
| 2026-12-30 19:03:02 | Magura (Kalu Ganga) | 2.00 | 🟢 Normal | 0.197 | 🔺 Rising |
| 2026-12-30 18:04:20 | Weraganthota (Mahaweli Ganga) | 0.59 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-30 18:02:09 | Putupaula (Kalu Ganga) | 0.68 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-30 19:01:16 | Ellagawa (Kalu Ganga) | 5.44 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-30 18:05:54 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-30 19:03:26 | Nakkala (Kumbukkan Oya) | 1.88 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-30 18:08:52 | Katharagama (Menik Ganga) | 0.98 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-30 18:05:38 | Horowpothana (Yan Oya) | 3.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 18:03:58 | Pitabeddara (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 19:03:13 | Wellawaya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-30 18:02:22 | Moragaswewa (Deduru Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-30 18:15:34 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 19:00:53 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-30 18:05:26 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-30 19:03:18 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 19:02:33 | Thalgahagoda (Nilwala Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-30 18:02:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.44 | 🟢 Normal | 0.000 |  |
| 2026-12-30 18:04:41 | Baddegama (Gin Ganga) | 1.34 | 🟢 Normal | -0.009 |  |
| 2026-12-30 18:07:42 | Padiyathalawa (Maduru Oya) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-30 19:02:06 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-30 19:01:39 | Kuda Oya (Kirindi Oya) | 1.76 | 🟢 Normal | -0.020 |  |
| 2026-12-30 19:02:22 | Dunamale (Aththanagalu Oya) | 1.18 | 🟢 Normal | -0.020 |  |
| 2026-12-30 19:01:10 | Thanamalwila (Kirindi Oya) | 1.90 | 🟢 Normal | -0.020 |  |
| 2026-12-30 18:02:27 | Panadugama (Nilwala Ganga) | 3.19 | 🟢 Normal | -0.020 |  |
| 2026-12-30 18:01:10 | Thanthirimale (Malwathu Oya) | 1.47 | 🟢 Normal | -0.021 |  |
| 2026-12-30 19:02:31 | Siyambalanduwa (Heda Oya) | 1.84 | 🟢 Normal | -0.031 |  |
| 2026-12-30 18:04:22 | Giriulla (Maha Oya) | 1.36 | 🟢 Normal | -0.040 |  |
| 2026-12-30 18:02:17 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.041 |  |
| 2026-12-30 18:01:46 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | -0.042 |  |
| 2026-12-30 18:02:26 | Norwood (Kelani Ganga) | 1.18 | 🟢 Normal | -0.050 |  |
| 2026-12-30 18:06:37 | Rathnapura (Kalu Ganga) | 2.45 | 🟢 Normal | -0.057 |  |
| 2026-12-30 17:05:29 | Galgamuwa (Mee Oya) | 0.56 | 🟢 Normal | -0.060 |  |
| 2026-12-30 18:02:57 | Hanwella (Kelani Ganga) | 1.44 | 🟢 Normal | -0.071 |  |
| 2026-12-30 19:03:20 | Thaldena (Mahaweli Ganga) | 1.35 | 🟢 Normal | -0.071 |  |
| 2026-12-30 19:02:22 | Glencourse (Kelani Ganga) | 9.42 | 🟢 Normal | -0.082 |  |
| 2026-12-30 18:01:52 | Badalgama (Maha Oya) | 2.79 | 🟢 Normal | -0.086 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)