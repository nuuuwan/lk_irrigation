# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_05:06:07-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,133 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Dunamale — Alert; 🟡 Panadugama — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **25** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 05:06:07 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | -0.029 |  |
| 2026-12-03 05:05:41 | Siyambalanduwa (Heda Oya) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-03 05:05:07 | Holombuwa (Kelani Ganga) | 1.04 | 🟢 Normal | -0.019 |  |
| 2026-12-03 05:05:05 | Thaldena (Mahaweli Ganga) | 0.50 | 🟢 Normal | -0.030 |  |
| 2026-12-03 05:04:30 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-03 05:04:08 | Glencourse (Kelani Ganga) | 11.25 | 🟢 Normal | -0.190 |  |
| 2026-12-03 05:04:06 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-03 05:03:24 | Wellawaya (Kirindi Oya) | 1.45 | 🟢 Normal | -0.048 |  |
| 2026-12-03 05:03:16 | Giriulla (Maha Oya) | 3.30 | 🟢 Normal | -0.082 |  |
| 2026-12-03 05:03:11 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.100 |  |
| 2026-12-03 05:02:57 | Pitabeddara (Nilwala Ganga) | 2.58 | 🟢 Normal | -288.000 |  |
| 2026-12-03 05:02:56 | Pitabeddara (Nilwala Ganga) | 2.66 | 🟢 Normal | -288.000 |  |
| 2026-12-03 05:02:55 | Moragaswewa (Deduru Oya) | 0.42 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 05:02:43 | Manampitiya (Mahaweli Ganga) | 2.09 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-03 05:02:28 | Yaka Wewa (Ma Oya) | 3.22 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-03 05:02:18 | Horowpothana (Yan Oya) | 4.78 | 🟢 Normal | -0.020 |  |
| 2026-12-03 05:02:10 | Hanwella (Kelani Ganga) | 3.58 | 🟢 Normal | -0.030 |  |
| 2026-12-03 05:01:57 | Ellagawa (Kalu Ganga) | 6.11 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-03 05:01:13 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | -0.107 |  |
| 2026-12-03 05:01:13 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-03 05:00:23 | Moraketiya (Walawe Ganga) | 2.50 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-03 05:00:19 | Peradeniya (Mahaweli Ganga) | 2.98 | 🟢 Normal | -0.138 |  |
| 2026-12-03 05:00:16 | Nakkala (Kumbukkan Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-03 05:00:10 | Thalgahagoda (Nilwala Ganga) | 1.29 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-03 04:43:35 | Putupaula (Kalu Ganga) | 1.09 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 04:03:36 | Dunamale (Aththanagalu Oya) | 3.55 | 🟡 Alert | 0.000 |  |
| 2026-12-03 04:01:18 | Panadugama (Nilwala Ganga) | 5.39 | 🟡 Alert | -0.053 |  |
| 2026-12-03 04:14:42 | Magura (Kalu Ganga) | 4.05 | 🟡 Alert | -288.000 |  |
| 2026-12-03 01:04:25 | Urawa (Nilwala Ganga) | 1.68 | 🟢 Normal | 7.087 | 🔺 Rising |
| 2026-12-03 04:05:23 | Badalgama (Maha Oya) | 3.43 | 🟢 Normal | 0.213 | 🔺 Rising |
| 2026-12-03 05:00:23 | Moraketiya (Walawe Ganga) | 2.50 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-02 18:02:44 | Weraganthota (Mahaweli Ganga) | -1.90 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-03 05:01:57 | Ellagawa (Kalu Ganga) | 6.11 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-03 05:02:43 | Manampitiya (Mahaweli Ganga) | 2.09 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-03 05:01:13 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-03 05:02:28 | Yaka Wewa (Ma Oya) | 3.22 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-03 05:04:30 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-03 05:00:10 | Thalgahagoda (Nilwala Ganga) | 1.29 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-03 05:02:55 | Moragaswewa (Deduru Oya) | 0.42 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 04:01:32 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-03 05:00:16 | Nakkala (Kumbukkan Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:09:41 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-03 04:11:00 | Deraniyagala (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-03 05:05:41 | Siyambalanduwa (Heda Oya) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-03 04:02:22 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 04:43:35 | Putupaula (Kalu Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-03 05:04:06 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-03 05:05:07 | Holombuwa (Kelani Ganga) | 1.04 | 🟢 Normal | -0.019 |  |
| 2026-12-03 05:02:18 | Horowpothana (Yan Oya) | 4.78 | 🟢 Normal | -0.020 |  |
| 2026-12-03 04:02:35 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | -0.021 |  |
| 2026-12-03 02:01:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.90 | 🟢 Normal | -0.022 |  |
| 2026-12-03 05:06:07 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | -0.029 |  |
| 2026-12-03 05:05:05 | Thaldena (Mahaweli Ganga) | 0.50 | 🟢 Normal | -0.030 |  |
| 2026-12-03 05:02:10 | Hanwella (Kelani Ganga) | 3.58 | 🟢 Normal | -0.030 |  |
| 2026-12-02 18:09:59 | Thanthirimale (Malwathu Oya) | 1.50 | 🟢 Normal | -0.035 |  |
| 2026-12-03 04:19:54 | Thawalama (Gin Ganga) | 2.70 | 🟢 Normal | -0.038 |  |
| 2026-12-03 05:03:24 | Wellawaya (Kirindi Oya) | 1.45 | 🟢 Normal | -0.048 |  |
| 2026-12-03 05:03:16 | Giriulla (Maha Oya) | 3.30 | 🟢 Normal | -0.082 |  |
| 2026-12-03 04:10:50 | Rathnapura (Kalu Ganga) | 2.57 | 🟢 Normal | -0.093 |  |
| 2026-12-03 05:03:11 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.100 |  |
| 2026-12-03 05:01:13 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | -0.107 |  |
| 2026-12-03 05:00:19 | Peradeniya (Mahaweli Ganga) | 2.98 | 🟢 Normal | -0.138 |  |
| 2026-12-03 05:04:08 | Glencourse (Kelani Ganga) | 11.25 | 🟢 Normal | -0.190 |  |
| 2026-12-03 05:02:57 | Pitabeddara (Nilwala Ganga) | 2.58 | 🟢 Normal | -288.000 |  |

## River Water Level Charts by Station

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)