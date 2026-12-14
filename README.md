# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--14_07:27:41-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,087 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 07:27:41 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-14 07:27:03 | Panadugama (Nilwala Ganga) | 3.29 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-14 07:17:32 | Moraketiya (Walawe Ganga) | 1.65 | 🟢 Normal | 24.750 | 🔺 Rising |
| 2026-12-14 07:16:12 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | 24.750 | 🔺 Rising |
| 2026-12-14 07:15:47 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-14 07:12:25 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-14 07:11:26 | Holombuwa (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-14 07:10:27 | Rathnapura (Kalu Ganga) | 2.02 | 🟢 Normal | -0.061 |  |
| 2026-12-14 07:09:18 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | -0.009 |  |
| 2026-12-14 07:08:28 | Baddegama (Gin Ganga) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-14 07:07:33 | Dunamale (Aththanagalu Oya) | 1.26 | 🟢 Normal | -0.018 |  |
| 2026-12-14 07:06:59 | Peradeniya (Mahaweli Ganga) | 3.50 | 🟢 Normal | -0.062 |  |
| 2026-12-14 07:05:46 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-14 07:05:36 | Badalgama (Maha Oya) | 3.21 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-14 07:05:27 | Siyambalanduwa (Heda Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-14 07:05:20 | Glencourse (Kelani Ganga) | 10.24 | 🟢 Normal | -0.104 |  |
| 2026-12-14 07:05:19 | Katharagama (Menik Ganga) | -0.01 | 🟢 Normal | -0.039 |  |
| 2026-12-14 07:04:53 | Hanwella (Kelani Ganga) | 2.32 | 🟢 Normal | -0.029 |  |
| 2026-12-14 07:04:26 | Moragaswewa (Deduru Oya) | 4.13 | 🟢 Normal | 0.000 |  |
| 2026-12-14 07:04:21 | Thaldena (Mahaweli Ganga) | 0.99 | 🟢 Normal | -0.020 |  |
| 2026-12-14 07:04:19 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 07:04:06 | Giriulla (Maha Oya) | 2.30 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-14 07:04:04 | Manampitiya (Mahaweli Ganga) | 3.52 | 🟡 Alert | 0.129 | 🔺 Rising |
| 2026-12-14 07:03:53 | Wellawaya (Kirindi Oya) | 0.94 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-14 07:03:49 | Putupaula (Kalu Ganga) | 1.00 | 🟢 Normal | 0.168 | 🔺 Rising |
| 2026-12-14 07:03:26 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | -0.031 |  |
| 2026-12-14 07:03:03 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | -0.073 |  |
| 2026-12-14 07:02:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.54 | 🟢 Normal | 0.167 | 🔺 Rising |
| 2026-12-14 07:02:42 | Magura (Kalu Ganga) | 2.40 | 🟢 Normal | -0.078 |  |
| 2026-12-14 07:02:39 | Thanthirimale (Malwathu Oya) | 2.58 | 🟢 Normal | -0.002 |  |
| 2026-12-14 07:02:22 | Ellagawa (Kalu Ganga) | 5.65 | 🟢 Normal | -0.023 |  |
| 2026-12-14 07:02:20 | Galgamuwa (Mee Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-14 07:02:14 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-14 07:02:11 | Thanamalwila (Kirindi Oya) | 1.11 | 🟢 Normal | -0.052 |  |
| 2026-12-14 07:01:29 | Horowpothana (Yan Oya) | 2.39 | 🟢 Normal | 11.613 | 🔺 Rising |
| 2026-12-14 07:00:58 | Horowpothana (Yan Oya) | 2.29 | 🟢 Normal | 11.613 | 🔺 Rising |
| 2026-12-14 07:00:49 | Weraganthota (Mahaweli Ganga) | -0.13 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-14 07:00:49 | Nakkala (Kumbukkan Oya) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-14 07:00:45 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | -0.036 |  |
| 2026-12-14 07:00:40 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 07:04:04 | Manampitiya (Mahaweli Ganga) | 3.52 | 🟡 Alert | 0.129 | 🔺 Rising |
| 2026-12-14 07:17:32 | Moraketiya (Walawe Ganga) | 1.65 | 🟢 Normal | 24.750 | 🔺 Rising |
| 2026-12-14 07:01:29 | Horowpothana (Yan Oya) | 2.39 | 🟢 Normal | 11.613 | 🔺 Rising |
| 2026-12-14 07:03:49 | Putupaula (Kalu Ganga) | 1.00 | 🟢 Normal | 0.168 | 🔺 Rising |
| 2026-12-14 07:02:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.54 | 🟢 Normal | 0.167 | 🔺 Rising |
| 2026-12-14 07:00:49 | Weraganthota (Mahaweli Ganga) | -0.13 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-14 07:00:08 | Thalgahagoda (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-14 07:04:06 | Giriulla (Maha Oya) | 2.30 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-14 07:05:36 | Badalgama (Maha Oya) | 3.21 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-14 07:27:03 | Panadugama (Nilwala Ganga) | 3.29 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-14 07:05:46 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-14 07:04:19 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 07:03:53 | Wellawaya (Kirindi Oya) | 0.94 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-14 07:04:26 | Moragaswewa (Deduru Oya) | 4.13 | 🟢 Normal | 0.000 |  |
| 2026-12-14 07:02:20 | Galgamuwa (Mee Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-14 07:27:41 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-14 07:08:28 | Baddegama (Gin Ganga) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-14 07:02:14 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-14 07:05:27 | Siyambalanduwa (Heda Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-14 07:11:26 | Holombuwa (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-14 07:12:25 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-14 07:15:47 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-14 07:02:39 | Thanthirimale (Malwathu Oya) | 2.58 | 🟢 Normal | -0.002 |  |
| 2026-12-14 07:09:18 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | -0.009 |  |
| 2026-12-14 07:00:49 | Nakkala (Kumbukkan Oya) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-14 07:07:33 | Dunamale (Aththanagalu Oya) | 1.26 | 🟢 Normal | -0.018 |  |
| 2026-12-14 07:04:21 | Thaldena (Mahaweli Ganga) | 0.99 | 🟢 Normal | -0.020 |  |
| 2026-12-14 07:02:22 | Ellagawa (Kalu Ganga) | 5.65 | 🟢 Normal | -0.023 |  |
| 2026-12-14 07:04:53 | Hanwella (Kelani Ganga) | 2.32 | 🟢 Normal | -0.029 |  |
| 2026-12-14 06:05:39 | Thawalama (Gin Ganga) | 1.72 | 🟢 Normal | -0.030 |  |
| 2026-12-14 07:03:26 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | -0.031 |  |
| 2026-12-14 07:00:45 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | -0.036 |  |
| 2026-12-14 07:05:19 | Katharagama (Menik Ganga) | -0.01 | 🟢 Normal | -0.039 |  |
| 2026-12-14 07:02:11 | Thanamalwila (Kirindi Oya) | 1.11 | 🟢 Normal | -0.052 |  |
| 2026-12-14 07:10:27 | Rathnapura (Kalu Ganga) | 2.02 | 🟢 Normal | -0.061 |  |
| 2026-12-14 07:06:59 | Peradeniya (Mahaweli Ganga) | 3.50 | 🟢 Normal | -0.062 |  |
| 2026-12-14 07:03:03 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | -0.073 |  |
| 2026-12-14 07:02:42 | Magura (Kalu Ganga) | 2.40 | 🟢 Normal | -0.078 |  |
| 2026-12-14 07:05:20 | Glencourse (Kelani Ganga) | 10.24 | 🟢 Normal | -0.104 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)