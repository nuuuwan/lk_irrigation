# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--02_03:29:40-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **331,185 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 03:29:40 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.023 |  |
| 2026-12-02 03:22:01 | Holombuwa (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:15:10 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:14:48 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:13:59 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:13:46 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | -0.008 |  |
| 2026-12-02 03:11:20 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.032 |  |
| 2026-12-02 03:10:59 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | -0.003 |  |
| 2026-12-02 03:08:27 | Padiyathalawa (Maduru Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:08:09 | Panadugama (Nilwala Ganga) | 4.26 | 🟢 Normal | -0.030 |  |
| 2026-12-02 03:07:07 | Badalgama (Maha Oya) | 2.63 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:07:03 | Hanwella (Kelani Ganga) | 1.57 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-02 03:06:54 | Urawa (Nilwala Ganga) | 1.38 | 🟢 Normal | -0.110 |  |
| 2026-12-02 03:06:51 | Peradeniya (Mahaweli Ganga) | 2.42 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-02 03:05:16 | Horowpothana (Yan Oya) | 1.95 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-02 03:04:33 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:04:13 | Baddegama (Gin Ganga) | 1.59 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-02 03:03:33 | Thaldena (Mahaweli Ganga) | 0.42 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 03:03:22 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:03:07 | Manampitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-02 03:02:52 | Rathnapura (Kalu Ganga) | 2.70 | 🟢 Normal | 0.128 | 🔺 Rising |
| 2026-12-02 03:02:48 | Siyambalanduwa (Heda Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:02:41 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:02:40 | Thalgahagoda (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:02:31 | Nakkala (Kumbukkan Oya) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-12-02 03:02:14 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:02:06 | Yaka Wewa (Ma Oya) | 0.52 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 03:02:02 | Glencourse (Kelani Ganga) | 9.91 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:01:54 | Moragaswewa (Deduru Oya) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:01:47 | Giriulla (Maha Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:01:39 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | -0.022 |  |
| 2026-12-02 03:01:37 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-02 03:01:23 | Ellagawa (Kalu Ganga) | 5.06 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 03:02:52 | Rathnapura (Kalu Ganga) | 2.70 | 🟢 Normal | 0.128 | 🔺 Rising |
| 2026-12-02 03:04:13 | Baddegama (Gin Ganga) | 1.59 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-02 03:03:07 | Manampitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-02 03:06:51 | Peradeniya (Mahaweli Ganga) | 2.42 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-02 03:07:03 | Hanwella (Kelani Ganga) | 1.57 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-02 03:02:06 | Yaka Wewa (Ma Oya) | 0.52 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 01:01:24 | Pitabeddara (Nilwala Ganga) | 1.28 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-02 03:03:33 | Thaldena (Mahaweli Ganga) | 0.42 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 03:05:16 | Horowpothana (Yan Oya) | 1.95 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-02 03:01:37 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-02 03:13:59 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:03:05 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:01:54 | Moragaswewa (Deduru Oya) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:01:47 | Giriulla (Maha Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:02:18 | Galgamuwa (Mee Oya) | 0.14 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:15:10 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:04:33 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:01:23 | Ellagawa (Kalu Ganga) | 5.06 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:08:27 | Padiyathalawa (Maduru Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:02:02 | Glencourse (Kelani Ganga) | 9.91 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:02:14 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:02:48 | Siyambalanduwa (Heda Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:02:41 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:03:22 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:07:07 | Badalgama (Maha Oya) | 2.63 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:22:01 | Holombuwa (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:00:47 | Thanthirimale (Malwathu Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:02:40 | Thalgahagoda (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:10:59 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | -0.003 |  |
| 2026-12-02 03:13:46 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | -0.008 |  |
| 2026-12-02 03:02:31 | Nakkala (Kumbukkan Oya) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-12-02 02:13:13 | Magura (Kalu Ganga) | 2.07 | 🟢 Normal | -0.019 |  |
| 2026-12-02 02:03:53 | Thawalama (Gin Ganga) | 2.17 | 🟢 Normal | -0.020 |  |
| 2026-12-02 02:02:25 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.18 | 🟢 Normal | -0.020 |  |
| 2026-12-02 03:01:39 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | -0.022 |  |
| 2026-12-02 03:29:40 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.023 |  |
| 2026-12-02 03:08:09 | Panadugama (Nilwala Ganga) | 4.26 | 🟢 Normal | -0.030 |  |
| 2026-12-02 03:11:20 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.032 |  |
| 2026-12-02 03:06:54 | Urawa (Nilwala Ganga) | 1.38 | 🟢 Normal | -0.110 |  |

## River Water Level Charts by Station

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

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

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)