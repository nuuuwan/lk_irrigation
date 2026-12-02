# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--02_16:16:59-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **331,692 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 16:16:59 | Urawa (Nilwala Ganga) | 2.26 | 🟢 Normal | 0.616 | 🔺 Rising |
| 2026-12-02 16:11:30 | Baddegama (Gin Ganga) | 1.83 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-02 16:09:01 | Thawalama (Gin Ganga) | 2.21 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-02 16:08:59 | Magura (Kalu Ganga) | 3.27 | 🟢 Normal | 0.341 | 🔺 Rising |
| 2026-12-02 16:08:26 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-02 16:08:25 | Rathnapura (Kalu Ganga) | 1.84 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 16:08:03 | Thalgahagoda (Nilwala Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-02 16:07:56 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-02 16:07:33 | Holombuwa (Kelani Ganga) | 1.01 | 🟢 Normal | 0.302 | 🔺 Rising |
| 2026-12-02 16:06:57 | Ellagawa (Kalu Ganga) | 5.90 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-02 16:06:52 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-02 16:06:22 | Moragaswewa (Deduru Oya) | 0.44 | 🟢 Normal | -0.009 |  |
| 2026-12-02 16:06:20 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | -0.040 |  |
| 2026-12-02 16:06:14 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 16:06:02 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-02 16:06:00 | Putupaula (Kalu Ganga) | 0.66 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 16:05:46 | Panadugama (Nilwala Ganga) | 4.25 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-02 16:05:39 | Peradeniya (Mahaweli Ganga) | 2.80 | 🟢 Normal | 0.000 |  |
| 2026-12-02 16:05:31 | Deraniyagala (Kelani Ganga) | 0.69 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-02 16:05:15 | Thaldena (Mahaweli Ganga) | 0.46 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-02 16:04:53 | Hanwella (Kelani Ganga) | 1.59 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-02 16:04:36 | Siyambalanduwa (Heda Oya) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-02 16:04:32 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-02 16:04:21 | Weraganthota (Mahaweli Ganga) | -1.92 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-02 16:04:20 | Pitabeddara (Nilwala Ganga) | 1.86 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-02 16:04:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.97 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-02 16:04:13 | Norwood (Kelani Ganga) | 1.26 | 🟢 Normal | -0.206 |  |
| 2026-12-02 16:04:09 | Padiyathalawa (Maduru Oya) | 0.50 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-02 16:04:03 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-02 16:03:34 | Manampitiya (Mahaweli Ganga) | 1.57 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 16:03:22 | Glencourse (Kelani Ganga) | 9.84 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-02 16:02:49 | Thanthirimale (Malwathu Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-02 16:02:48 | Thanthirimale (Malwathu Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-02 16:02:46 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-02 16:02:20 | Yaka Wewa (Ma Oya) | 0.75 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-02 16:02:14 | Giriulla (Maha Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-02 16:02:05 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 16:01:47 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | -0.011 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 16:16:59 | Urawa (Nilwala Ganga) | 2.26 | 🟢 Normal | 0.616 | 🔺 Rising |
| 2026-12-02 16:08:59 | Magura (Kalu Ganga) | 3.27 | 🟢 Normal | 0.341 | 🔺 Rising |
| 2026-12-02 16:07:33 | Holombuwa (Kelani Ganga) | 1.01 | 🟢 Normal | 0.302 | 🔺 Rising |
| 2026-12-02 16:00:53 | Horowpothana (Yan Oya) | 2.54 | 🟢 Normal | 0.191 | 🔺 Rising |
| 2026-12-02 16:09:01 | Thawalama (Gin Ganga) | 2.21 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-02 16:06:57 | Ellagawa (Kalu Ganga) | 5.90 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-02 16:11:30 | Baddegama (Gin Ganga) | 1.83 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-02 16:05:31 | Deraniyagala (Kelani Ganga) | 0.69 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-02 16:05:46 | Panadugama (Nilwala Ganga) | 4.25 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-02 16:04:53 | Hanwella (Kelani Ganga) | 1.59 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-02 16:04:32 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-02 16:04:20 | Pitabeddara (Nilwala Ganga) | 1.86 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-02 16:04:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.97 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-02 16:02:20 | Yaka Wewa (Ma Oya) | 0.75 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-02 16:03:22 | Glencourse (Kelani Ganga) | 9.84 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-02 16:06:52 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-02 16:04:21 | Weraganthota (Mahaweli Ganga) | -1.92 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-02 16:00:38 | Nakkala (Kumbukkan Oya) | 1.04 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 16:02:05 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 16:04:09 | Padiyathalawa (Maduru Oya) | 0.50 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-02 16:05:15 | Thaldena (Mahaweli Ganga) | 0.46 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-02 16:06:00 | Putupaula (Kalu Ganga) | 0.66 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 16:03:34 | Manampitiya (Mahaweli Ganga) | 1.57 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 16:08:25 | Rathnapura (Kalu Ganga) | 1.84 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 16:07:56 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-02 16:02:46 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-02 16:04:03 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-02 16:04:36 | Siyambalanduwa (Heda Oya) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-02 16:06:14 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 16:08:26 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-02 16:02:49 | Thanthirimale (Malwathu Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-02 16:05:39 | Peradeniya (Mahaweli Ganga) | 2.80 | 🟢 Normal | 0.000 |  |
| 2026-12-02 16:08:03 | Thalgahagoda (Nilwala Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-02 16:06:02 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-02 16:06:22 | Moragaswewa (Deduru Oya) | 0.44 | 🟢 Normal | -0.009 |  |
| 2026-12-02 16:02:14 | Giriulla (Maha Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-02 16:01:47 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | -0.011 |  |
| 2026-12-02 16:06:20 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | -0.040 |  |
| 2026-12-02 16:04:13 | Norwood (Kelani Ganga) | 1.26 | 🟢 Normal | -0.206 |  |

## River Water Level Charts by Station

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)