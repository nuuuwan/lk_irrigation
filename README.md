# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_02:14:58-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,727 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **30** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 02:14:58 | Rathnapura (Kalu Ganga) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:12:44 | Dunamale (Aththanagalu Oya) | 1.99 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:11:38 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-06 02:09:23 | Rathnapura (Kalu Ganga) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:07:53 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.163 |  |
| 2026-12-06 02:07:47 | Dunamale (Aththanagalu Oya) | 1.99 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:07:20 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:06:36 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:06:23 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:06:22 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:05:15 | Siyambalanduwa (Heda Oya) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-06 02:05:09 | Thawalama (Gin Ganga) | 2.28 | 🟢 Normal | -0.029 |  |
| 2026-12-06 02:04:18 | Manampitiya (Mahaweli Ganga) | 3.50 | 🟡 Alert | 0.082 | 🔺 Rising |
| 2026-12-06 02:03:39 | Padiyathalawa (Maduru Oya) | 3.00 | 🟢 Normal | -0.385 |  |
| 2026-12-06 02:03:28 | Peradeniya (Mahaweli Ganga) | 2.98 | 🟢 Normal | -0.039 |  |
| 2026-12-06 02:03:25 | Horowpothana (Yan Oya) | 4.05 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-06 02:03:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.60 | 🟢 Normal | -0.040 |  |
| 2026-12-06 02:03:23 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.005 |  |
| 2026-12-06 02:02:59 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 02:02:50 | Moragaswewa (Deduru Oya) | 4.05 | 🟢 Normal | 0.210 | 🔺 Rising |
| 2026-12-06 02:02:42 | Giriulla (Maha Oya) | 1.82 | 🟢 Normal | -0.010 |  |
| 2026-12-06 02:02:42 | Nakkala (Kumbukkan Oya) | 1.81 | 🟢 Normal | -0.059 |  |
| 2026-12-06 02:02:34 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | -0.034 |  |
| 2026-12-06 02:02:13 | Pitabeddara (Nilwala Ganga) | 1.86 | 🟢 Normal | -0.046 |  |
| 2026-12-06 02:02:11 | Thaldena (Mahaweli Ganga) | 1.08 | 🟢 Normal | -0.102 |  |
| 2026-12-06 02:02:06 | Badalgama (Maha Oya) | 2.99 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 02:01:58 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:01:40 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 02:01:26 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:01:12 | Glencourse (Kelani Ganga) | 9.98 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 02:04:18 | Manampitiya (Mahaweli Ganga) | 3.50 | 🟡 Alert | 0.082 | 🔺 Rising |
| 2026-12-06 01:19:45 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | 0.000 |  |
| 2026-12-06 01:07:23 | Panadugama (Nilwala Ganga) | 5.04 | 🟡 Alert | -0.037 |  |
| 2026-12-05 18:04:04 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 1.410 | 🔺 Rising |
| 2026-12-06 02:02:50 | Moragaswewa (Deduru Oya) | 4.05 | 🟢 Normal | 0.210 | 🔺 Rising |
| 2026-12-06 01:18:50 | Baddegama (Gin Ganga) | 2.46 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-06 01:01:43 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-06 02:03:25 | Horowpothana (Yan Oya) | 4.05 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-06 02:01:40 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 02:02:59 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 00:09:33 | Hanwella (Kelani Ganga) | 1.72 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-06 02:02:06 | Badalgama (Maha Oya) | 2.99 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 02:11:38 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-06 02:06:23 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:01:58 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:09:42 | Galgamuwa (Mee Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:12:44 | Dunamale (Aththanagalu Oya) | 1.99 | 🟢 Normal | 0.000 |  |
| 2026-12-06 01:06:29 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:07:20 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:14:58 | Rathnapura (Kalu Ganga) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:05:19 | Thanthirimale (Malwathu Oya) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:06:36 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:03:23 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.005 |  |
| 2026-12-06 02:05:15 | Siyambalanduwa (Heda Oya) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-06 02:02:42 | Giriulla (Maha Oya) | 1.82 | 🟢 Normal | -0.010 |  |
| 2026-12-06 02:01:12 | Glencourse (Kelani Ganga) | 9.98 | 🟢 Normal | -0.010 |  |
| 2026-12-06 01:13:29 | Putupaula (Kalu Ganga) | 1.22 | 🟢 Normal | -0.018 |  |
| 2026-12-06 02:05:09 | Thawalama (Gin Ganga) | 2.28 | 🟢 Normal | -0.029 |  |
| 2026-12-06 02:02:34 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | -0.034 |  |
| 2026-12-06 02:03:28 | Peradeniya (Mahaweli Ganga) | 2.98 | 🟢 Normal | -0.039 |  |
| 2026-12-06 02:03:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.60 | 🟢 Normal | -0.040 |  |
| 2026-12-06 01:06:12 | Magura (Kalu Ganga) | 2.26 | 🟢 Normal | -0.044 |  |
| 2026-12-06 02:02:13 | Pitabeddara (Nilwala Ganga) | 1.86 | 🟢 Normal | -0.046 |  |
| 2026-12-06 01:18:03 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.048 |  |
| 2026-12-06 01:05:18 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | -0.050 |  |
| 2026-12-06 02:02:42 | Nakkala (Kumbukkan Oya) | 1.81 | 🟢 Normal | -0.059 |  |
| 2026-12-06 02:02:11 | Thaldena (Mahaweli Ganga) | 1.08 | 🟢 Normal | -0.102 |  |
| 2026-12-06 02:07:53 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.163 |  |
| 2026-12-06 02:03:39 | Padiyathalawa (Maduru Oya) | 3.00 | 🟢 Normal | -0.385 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)