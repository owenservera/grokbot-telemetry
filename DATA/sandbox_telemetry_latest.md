# sandbox_telemetry_parse — 2026-12-17 15:10:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4860675 lines=10557
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4739 |
| `process_role_sample` | 4739 |
| `store_fuse_start` | 1069 |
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
| `chromeBrowserPssKb` | {'int': 4739} |
| `chromeGpuPssKb` | {'int': 4739} |
| `chromeOtherPssKb` | {'int': 4739} |
| `chromeProcesses` | {'int': 4739} |
| `chromeProfiles` | {'int': 4739} |
| `chromeRendererMaxPssKb` | {'int': 4739} |
| `chromeRendererPssKb` | {'int': 4739} |
| `chromeRenderers` | {'int': 4739} |
| `chromeTabs` | {'int': 4739} |
| `chromeTabsProbedProfiles` | {'int': 4739} |
| `chromeUtilityPssKb` | {'int': 4739} |
| `desktopPssKb` | {'int': 4739} |
| `hostPssKb` | {'int': 4739} |
| `kind` | {'str': 4739} |
| `memAvailableKb` | {'int': 4739} |
| `memTotalKb` | {'int': 4739} |
| `otherPssKb` | {'int': 4739} |
| `processes` | {'int': 4739} |
| `pssFallbackProcesses` | {'int': 4739} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4739} |
| `boundedLogPssKb` | {'int': 4739} |
| `boxNodeOtherPssKb` | {'int': 4739} |
| `cookiePersistPssKb` | {'int': 4739} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4739} |
| `execDaemonWindowProcesses` | {'int': 4739} |
| `execDaemonWindowPssKb` | {'int': 4739} |
| `kind` | {'str': 4739} |
| `playwrightServerPssKb` | {'int': 4739} |
| `playwrightWorkerPssKb` | {'int': 4739} |
| `sandHostPssKb` | {'int': 4739} |
| `sessionSyncPssKb` | {'int': 4739} |
| `supervisorPssKb` | {'int': 4739} |
| `uaGovernorPssKb` | {'int': 4739} |
| `unrecognizedNodeProcesses` | {'int': 4739} |
| `unrecognizedNodePssKb` | {'int': 4739} |
| `webBotAuthPssKb` | {'int': 4739} |
| `windowRouterPssKb` | {'int': 4739} |
| `xfcePanelPssKb` | {'int': 4739} |
| `xvfbPssKb` | {'int': 4739} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1069} |
| `kind` | {'str': 1069} |
| `source` | {'str': 1069} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4739 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
