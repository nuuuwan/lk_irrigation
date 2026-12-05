# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_03:02:07-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,740 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **13** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 03:02:07 | Thawalama (Gin Ganga) | 2.23 | 🟢 Normal | -0.053 |  |
| 2026-12-06 03:02:01 | Siyambalanduwa (Heda Oya) | 1.02 | 🟢 Normal | -0.011 |  |
| 2026-12-06 03:01:56 | Moragaswewa (Deduru Oya) | 4.12 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-06 03:01:47 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:01:29 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:01:16 | Horowpothana (Yan Oya) | 4.12 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-06 03:01:14 | Nakkala (Kumbukkan Oya) | 1.74 | 🟢 Normal | -0.072 |  |
| 2026-12-06 03:00:34 | Thaldena (Mahaweli Ganga) | 1.03 | 🟢 Normal | -0.051 |  |
| 2026-12-06 02:49:47 | Padiyathalawa (Maduru Oya) | 0.30 | 🟢 Normal | -3.512 |  |
| 2026-12-06 02:48:35 | Panadugama (Nilwala Ganga) | 5.01 | 🟡 Alert | -0.018 |  |
| 2026-12-06 02:47:51 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-06 02:41:46 | Deraniyagala (Kelani Ganga) | 0.47 | 🟢 Normal | -0.019 |  |
| 2026-12-06 02:36:02 | Hanwella (Kelani Ganga) | 1.76 | 🟢 Normal | 0.016 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 02:04:18 | Manampitiya (Mahaweli Ganga) | 3.50 | 🟡 Alert | 0.082 | 🔺 Rising |
| 2026-12-06 01:19:45 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | 0.000 |  |
| 2026-12-06 02:48:35 | Panadugama (Nilwala Ganga) | 5.01 | 🟡 Alert | -0.018 |  |
| 2026-12-05 18:04:04 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 1.410 | 🔺 Rising |
| 2026-12-06 01:18:50 | Baddegama (Gin Ganga) | 2.46 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-06 03:01:16 | Horowpothana (Yan Oya) | 4.12 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-06 03:01:56 | Moragaswewa (Deduru Oya) | 4.12 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-06 02:02:59 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 02:36:02 | Hanwella (Kelani Ganga) | 1.76 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-06 02:47:51 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-06 02:02:06 | Badalgama (Maha Oya) | 2.99 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 02:11:38 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-06 02:06:23 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:01:47 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:09:42 | Galgamuwa (Mee Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:12:44 | Dunamale (Aththanagalu Oya) | 1.99 | 🟢 Normal | 0.000 |  |
| 2026-12-06 01:06:29 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:07:20 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:14:58 | Rathnapura (Kalu Ganga) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:05:19 | Thanthirimale (Malwathu Oya) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:01:29 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:06:36 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:03:23 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.005 |  |
| 2026-12-06 02:02:42 | Giriulla (Maha Oya) | 1.82 | 🟢 Normal | -0.010 |  |
| 2026-12-06 02:01:12 | Glencourse (Kelani Ganga) | 9.98 | 🟢 Normal | -0.010 |  |
| 2026-12-06 03:02:01 | Siyambalanduwa (Heda Oya) | 1.02 | 🟢 Normal | -0.011 |  |
| 2026-12-06 01:13:29 | Putupaula (Kalu Ganga) | 1.22 | 🟢 Normal | -0.018 |  |
| 2026-12-06 02:41:46 | Deraniyagala (Kelani Ganga) | 0.47 | 🟢 Normal | -0.019 |  |
| 2026-12-06 02:02:34 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | -0.034 |  |
| 2026-12-06 02:03:28 | Peradeniya (Mahaweli Ganga) | 2.98 | 🟢 Normal | -0.039 |  |
| 2026-12-06 02:03:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.60 | 🟢 Normal | -0.040 |  |
| 2026-12-06 01:06:12 | Magura (Kalu Ganga) | 2.26 | 🟢 Normal | -0.044 |  |
| 2026-12-06 02:02:13 | Pitabeddara (Nilwala Ganga) | 1.86 | 🟢 Normal | -0.046 |  |
| 2026-12-06 01:18:03 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.048 |  |
| 2026-12-06 03:00:34 | Thaldena (Mahaweli Ganga) | 1.03 | 🟢 Normal | -0.051 |  |
| 2026-12-06 03:02:07 | Thawalama (Gin Ganga) | 2.23 | 🟢 Normal | -0.053 |  |
| 2026-12-06 03:01:14 | Nakkala (Kumbukkan Oya) | 1.74 | 🟢 Normal | -0.072 |  |
| 2026-12-06 02:07:53 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.163 |  |
| 2026-12-06 02:49:47 | Padiyathalawa (Maduru Oya) | 0.30 | 🟢 Normal | -3.512 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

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

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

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

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)