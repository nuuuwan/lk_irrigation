# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_00:15:42-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,173 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **14** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 00:15:42 | Glencourse (Kelani Ganga) | 10.51 | 🟢 Normal | 0.147 | 🔺 Rising |
| 2026-12-30 00:13:37 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.044 |  |
| 2026-12-30 00:09:56 | Moraketiya (Walawe Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-30 00:09:55 | Nawalapitiya (Mahaweli Ganga) | 1.50 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-30 00:09:14 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.28 | 🟢 Normal | -0.032 |  |
| 2026-12-30 00:08:46 | Hanwella (Kelani Ganga) | 1.09 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-30 00:08:20 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-30 00:08:00 | Katharagama (Menik Ganga) | 0.25 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-30 00:07:37 | Putupaula (Kalu Ganga) | 0.50 | 🟢 Normal | -0.069 |  |
| 2026-12-30 00:07:23 | Holombuwa (Kelani Ganga) | 0.55 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-30 00:06:57 | Nakkala (Kumbukkan Oya) | 2.90 | 🟢 Normal | -0.815 |  |
| 2026-12-30 00:06:31 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 00:06:13 | Thalgahagoda (Nilwala Ganga) | 0.51 | 🟢 Normal | -0.024 |  |
| 2026-12-30 00:06:00 | Siyambalanduwa (Heda Oya) | 4.22 | 🟢 Normal | 0.313 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 00:06:00 | Siyambalanduwa (Heda Oya) | 4.22 | 🟢 Normal | 0.313 | 🔺 Rising |
| 2026-12-30 00:05:36 | Dunamale (Aththanagalu Oya) | 1.70 | 🟢 Normal | 0.182 | 🔺 Rising |
| 2026-12-30 00:03:38 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.176 | 🔺 Rising |
| 2026-12-30 00:15:42 | Glencourse (Kelani Ganga) | 10.51 | 🟢 Normal | 0.147 | 🔺 Rising |
| 2026-12-30 00:00:47 | Moragaswewa (Deduru Oya) | 0.58 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-30 00:04:12 | Deraniyagala (Kelani Ganga) | 0.93 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-30 00:03:40 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-30 00:07:23 | Holombuwa (Kelani Ganga) | 0.55 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-30 00:08:46 | Hanwella (Kelani Ganga) | 1.09 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-30 00:08:00 | Katharagama (Menik Ganga) | 0.25 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-30 00:09:55 | Nawalapitiya (Mahaweli Ganga) | 1.50 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-30 00:04:40 | Baddegama (Gin Ganga) | 1.57 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-30 00:06:31 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 00:03:20 | Ellagawa (Kalu Ganga) | 5.08 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-29 18:01:37 | Galgamuwa (Mee Oya) | 0.84 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-30 00:01:23 | Horowpothana (Yan Oya) | 2.55 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 00:05:40 | Thawalama (Gin Ganga) | 1.69 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 00:08:20 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-29 23:02:08 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-30 00:02:55 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-30 00:01:56 | Padiyathalawa (Maduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-30 00:09:56 | Moraketiya (Walawe Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-30 00:05:28 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-30 00:03:41 | Manampitiya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-30 00:04:11 | Rathnapura (Kalu Ganga) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-29 18:07:48 | Thanthirimale (Malwathu Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-30 00:05:04 | Urawa (Nilwala Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 00:04:17 | Pitabeddara (Nilwala Ganga) | 0.82 | 🟢 Normal | -0.019 |  |
| 2026-12-30 00:06:13 | Thalgahagoda (Nilwala Ganga) | 0.51 | 🟢 Normal | -0.024 |  |
| 2026-12-30 00:04:22 | Thaldena (Mahaweli Ganga) | 1.84 | 🟢 Normal | -0.029 |  |
| 2026-12-30 00:09:14 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.28 | 🟢 Normal | -0.032 |  |
| 2026-12-30 00:02:17 | Panadugama (Nilwala Ganga) | 3.58 | 🟢 Normal | -0.036 |  |
| 2026-12-29 18:00:13 | Weraganthota (Mahaweli Ganga) | -1.30 | 🟢 Normal | -0.040 |  |
| 2026-12-30 00:13:37 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.044 |  |
| 2026-12-30 00:02:23 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | -0.058 |  |
| 2026-12-30 00:07:37 | Putupaula (Kalu Ganga) | 0.50 | 🟢 Normal | -0.069 |  |
| 2026-12-30 00:03:20 | Wellawaya (Kirindi Oya) | 1.91 | 🟢 Normal | -0.296 |  |
| 2026-12-30 00:06:57 | Nakkala (Kumbukkan Oya) | 2.90 | 🟢 Normal | -0.815 |  |
| 2026-12-30 00:02:44 | Magura (Kalu Ganga) | 2.10 | 🟢 Normal | -72.000 |  |

## River Water Level Charts by Station

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)