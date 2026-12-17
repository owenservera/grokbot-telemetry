# sandbox_telemetry_parse — 2026-12-17 18:42:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5024645 lines=10906
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4899 |
| `process_role_sample` | 4899 |
| `store_fuse_start` | 1098 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 4899} |
| `chromeGpuPssKb` | {'int': 4899} |
| `chromeOtherPssKb` | {'int': 4899} |
| `chromeProcesses` | {'int': 4899} |
| `chromeProfiles` | {'int': 4899} |
| `chromeRendererMaxPssKb` | {'int': 4899} |
| `chromeRendererPssKb` | {'int': 4899} |
| `chromeRenderers` | {'int': 4899} |
| `chromeTabs` | {'int': 4899} |
| `chromeTabsProbedProfiles` | {'int': 4899} |
| `chromeUtilityPssKb` | {'int': 4899} |
| `desktopPssKb` | {'int': 4899} |
| `hostPssKb` | {'int': 4899} |
| `kind` | {'str': 4899} |
| `memAvailableKb` | {'int': 4899} |
| `memTotalKb` | {'int': 4899} |
| `otherPssKb` | {'int': 4899} |
| `processes` | {'int': 4899} |
| `pssFallbackProcesses` | {'int': 4899} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4899} |
| `boundedLogPssKb` | {'int': 4899} |
| `boxNodeOtherPssKb` | {'int': 4899} |
| `cookiePersistPssKb` | {'int': 4899} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4899} |
| `execDaemonWindowProcesses` | {'int': 4899} |
| `execDaemonWindowPssKb` | {'int': 4899} |
| `kind` | {'str': 4899} |
| `playwrightServerPssKb` | {'int': 4899} |
| `playwrightWorkerPssKb` | {'int': 4899} |
| `sandHostPssKb` | {'int': 4899} |
| `sessionSyncPssKb` | {'int': 4899} |
| `supervisorPssKb` | {'int': 4899} |
| `uaGovernorPssKb` | {'int': 4899} |
| `unrecognizedNodeProcesses` | {'int': 4899} |
| `unrecognizedNodePssKb` | {'int': 4899} |
| `webBotAuthPssKb` | {'int': 4899} |
| `windowRouterPssKb` | {'int': 4899} |
| `xfcePanelPssKb` | {'int': 4899} |
| `xvfbPssKb` | {'int': 4899} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1098} |
| `kind` | {'str': 1098} |
| `source` | {'str': 1098} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4899 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
