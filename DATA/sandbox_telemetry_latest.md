# sandbox_telemetry_parse — 2026-12-22 21:01:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7903272 lines=17145
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7710 |
| `process_role_sample` | 7710 |
| `store_fuse_start` | 1713 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 7710} |
| `chromeGpuPssKb` | {'int': 7710} |
| `chromeOtherPssKb` | {'int': 7710} |
| `chromeProcesses` | {'int': 7710} |
| `chromeProfiles` | {'int': 7710} |
| `chromeRendererMaxPssKb` | {'int': 7710} |
| `chromeRendererPssKb` | {'int': 7710} |
| `chromeRenderers` | {'int': 7710} |
| `chromeTabs` | {'int': 7710} |
| `chromeTabsProbedProfiles` | {'int': 7710} |
| `chromeUtilityPssKb` | {'int': 7710} |
| `desktopPssKb` | {'int': 7710} |
| `hostPssKb` | {'int': 7710} |
| `kind` | {'str': 7710} |
| `memAvailableKb` | {'int': 7710} |
| `memTotalKb` | {'int': 7710} |
| `otherPssKb` | {'int': 7710} |
| `processes` | {'int': 7710} |
| `pssFallbackProcesses` | {'int': 7710} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7710} |
| `boundedLogPssKb` | {'int': 7710} |
| `boxNodeOtherPssKb` | {'int': 7710} |
| `cookiePersistPssKb` | {'int': 7710} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7710} |
| `execDaemonWindowProcesses` | {'int': 7710} |
| `execDaemonWindowPssKb` | {'int': 7710} |
| `kind` | {'str': 7710} |
| `playwrightServerPssKb` | {'int': 7710} |
| `playwrightWorkerPssKb` | {'int': 7710} |
| `sandHostPssKb` | {'int': 7710} |
| `sessionSyncPssKb` | {'int': 7710} |
| `supervisorPssKb` | {'int': 7710} |
| `uaGovernorPssKb` | {'int': 7710} |
| `unrecognizedNodeProcesses` | {'int': 7710} |
| `unrecognizedNodePssKb` | {'int': 7710} |
| `webBotAuthPssKb` | {'int': 7710} |
| `windowRouterPssKb` | {'int': 7710} |
| `xfcePanelPssKb` | {'int': 7710} |
| `xvfbPssKb` | {'int': 7710} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1713} |
| `kind` | {'str': 1713} |
| `source` | {'str': 1713} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7710 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
