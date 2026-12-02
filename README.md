# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--02_19:34:43-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **331,806 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 19:34:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.10 | 🟢 Normal | -0.026 |  |
| 2026-12-02 19:14:51 | Baddegama (Gin Ganga) | 2.08 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-02 19:12:44 | Peradeniya (Mahaweli Ganga) | 2.86 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-02 19:11:05 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-02 19:10:22 | Putupaula (Kalu Ganga) | 0.77 | 🟢 Normal | -0.017 |  |
| 2026-12-02 19:09:11 | Badalgama (Maha Oya) | 2.61 | 🟢 Normal | -0.010 |  |
| 2026-12-02 19:08:51 | Urawa (Nilwala Ganga) | 2.22 | 🟢 Normal | -0.061 |  |
| 2026-12-02 19:08:35 | Thawalama (Gin Ganga) | 2.66 | 🟢 Normal | -0.027 |  |
| 2026-12-02 19:08:34 | Rathnapura (Kalu Ganga) | 2.31 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-12-02 19:08:22 | Wellawaya (Kirindi Oya) | 1.36 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-02 19:07:35 | Kithulgala (Kelani Ganga) | 2.05 | 🟢 Normal | -0.019 |  |
| 2026-12-02 19:07:14 | Norwood (Kelani Ganga) | 1.10 | 🟢 Normal | -0.038 |  |
| 2026-12-02 19:06:51 | Manampitiya (Mahaweli Ganga) | 1.63 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-02 19:06:02 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-02 19:05:17 | Giriulla (Maha Oya) | 1.43 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-02 19:04:56 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2026-12-02 19:04:44 | Glencourse (Kelani Ganga) | 11.12 | 🟢 Normal | 0.547 | 🔺 Rising |
| 2026-12-02 19:04:33 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.065 | 🔺 Rising |
| 2026-12-02 19:04:10 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.332 | 🔺 Rising |
| 2026-12-02 19:03:59 | Holombuwa (Kelani Ganga) | 1.34 | 🟢 Normal | 0.105 | 🔺 Rising |
| 2026-12-02 19:03:25 | Moragaswewa (Deduru Oya) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-02 19:03:13 | Deraniyagala (Kelani Ganga) | 0.93 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-02 19:03:06 | Ellagawa (Kalu Ganga) | 5.96 | 🟢 Normal | 0.000 |  |
| 2026-12-02 19:03:04 | Nakkala (Kumbukkan Oya) | 1.01 | 🟢 Normal | -0.010 |  |
| 2026-12-02 19:02:25 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 19:02:18 | Hanwella (Kelani Ganga) | 1.85 | 🟢 Normal | 0.114 | 🔺 Rising |
| 2026-12-02 19:02:17 | Horowpothana (Yan Oya) | 4.75 | 🟢 Normal | 0.388 | 🔺 Rising |
| 2026-12-02 19:02:15 | Nawalapitiya (Mahaweli Ganga) | 2.40 | 🟢 Normal | -0.100 |  |
| 2026-12-02 19:02:08 | Thaldena (Mahaweli Ganga) | 0.50 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-02 19:01:44 | Panadugama (Nilwala Ganga) | 5.02 | 🟡 Alert | 0.303 | 🔺 Rising |
| 2026-12-02 19:01:23 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-02 19:01:19 | Yaka Wewa (Ma Oya) | 1.05 | 🟢 Normal | 0.153 | 🔺 Rising |
| 2026-12-02 19:01:10 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-02 19:01:01 | Pitabeddara (Nilwala Ganga) | 2.67 | 🟢 Normal | 0.408 | 🔺 Rising |
| 2026-12-02 19:00:53 | Magura (Kalu Ganga) | 4.39 | 🟡 Alert | 0.198 | 🔺 Rising |
| 2026-12-02 19:00:17 | Siyambalanduwa (Heda Oya) | 0.82 | 🟢 Normal | 0.061 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 19:01:44 | Panadugama (Nilwala Ganga) | 5.02 | 🟡 Alert | 0.303 | 🔺 Rising |
| 2026-12-02 19:00:53 | Magura (Kalu Ganga) | 4.39 | 🟡 Alert | 0.198 | 🔺 Rising |
| 2026-12-02 19:04:44 | Glencourse (Kelani Ganga) | 11.12 | 🟢 Normal | 0.547 | 🔺 Rising |
| 2026-12-02 19:01:01 | Pitabeddara (Nilwala Ganga) | 2.67 | 🟢 Normal | 0.408 | 🔺 Rising |
| 2026-12-02 19:02:17 | Horowpothana (Yan Oya) | 4.75 | 🟢 Normal | 0.388 | 🔺 Rising |
| 2026-12-02 19:04:10 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.332 | 🔺 Rising |
| 2026-12-02 19:01:19 | Yaka Wewa (Ma Oya) | 1.05 | 🟢 Normal | 0.153 | 🔺 Rising |
| 2026-12-02 19:08:34 | Rathnapura (Kalu Ganga) | 2.31 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-12-02 19:02:18 | Hanwella (Kelani Ganga) | 1.85 | 🟢 Normal | 0.114 | 🔺 Rising |
| 2026-12-02 19:03:59 | Holombuwa (Kelani Ganga) | 1.34 | 🟢 Normal | 0.105 | 🔺 Rising |
| 2026-12-02 19:04:33 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.065 | 🔺 Rising |
| 2026-12-02 19:03:13 | Deraniyagala (Kelani Ganga) | 0.93 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-02 19:00:17 | Siyambalanduwa (Heda Oya) | 0.82 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-02 19:05:17 | Giriulla (Maha Oya) | 1.43 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-02 18:02:44 | Weraganthota (Mahaweli Ganga) | -1.90 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-02 19:02:08 | Thaldena (Mahaweli Ganga) | 0.50 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-02 19:11:05 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-02 19:08:22 | Wellawaya (Kirindi Oya) | 1.36 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-02 19:14:51 | Baddegama (Gin Ganga) | 2.08 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-02 19:06:51 | Manampitiya (Mahaweli Ganga) | 1.63 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-02 19:02:25 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 19:12:44 | Peradeniya (Mahaweli Ganga) | 2.86 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-02 19:03:25 | Moragaswewa (Deduru Oya) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:09:41 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-02 19:03:06 | Ellagawa (Kalu Ganga) | 5.96 | 🟢 Normal | 0.000 |  |
| 2026-12-02 19:01:23 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-02 19:04:56 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2026-12-02 19:01:10 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-02 19:06:02 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-02 19:09:11 | Badalgama (Maha Oya) | 2.61 | 🟢 Normal | -0.010 |  |
| 2026-12-02 19:03:04 | Nakkala (Kumbukkan Oya) | 1.01 | 🟢 Normal | -0.010 |  |
| 2026-12-02 19:10:22 | Putupaula (Kalu Ganga) | 0.77 | 🟢 Normal | -0.017 |  |
| 2026-12-02 19:07:35 | Kithulgala (Kelani Ganga) | 2.05 | 🟢 Normal | -0.019 |  |
| 2026-12-02 19:34:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.10 | 🟢 Normal | -0.026 |  |
| 2026-12-02 19:08:35 | Thawalama (Gin Ganga) | 2.66 | 🟢 Normal | -0.027 |  |
| 2026-12-02 18:09:59 | Thanthirimale (Malwathu Oya) | 1.50 | 🟢 Normal | -0.035 |  |
| 2026-12-02 19:07:14 | Norwood (Kelani Ganga) | 1.10 | 🟢 Normal | -0.038 |  |
| 2026-12-02 19:08:51 | Urawa (Nilwala Ganga) | 2.22 | 🟢 Normal | -0.061 |  |
| 2026-12-02 19:02:15 | Nawalapitiya (Mahaweli Ganga) | 2.40 | 🟢 Normal | -0.100 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)