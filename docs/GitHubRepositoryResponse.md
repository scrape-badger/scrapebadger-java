

# GitHubRepositoryResponse

Default-branch repository detail and native website sections.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**repository** | **GitHubRepositoryIdentity** |  |  |
|**latestCommit** | **GitHubLatestCommit** |  |  [optional] |
|**readme** | **GitHubRepositoryReadme** |  |  [optional] |
|**files** | **List&lt;GitHubRepositoryFile&gt;** |  |  [optional] |
|**languages** | **List&lt;GitHubRepositoryLanguage&gt;** |  |  [optional] |
|**latestRelease** | **GitHubRepositoryRelease** |  |  [optional] |
|**contributors** | **List&lt;GitHubRepositoryAccount&gt;** |  |  [optional] |
|**contributorsTruncated** | **Boolean** |  |  [optional] |
|**dependents** | **List&lt;GitHubRepositoryAccount&gt;** | Dependent owner account preview; not a repository or dependency tree. |  [optional] |
|**dependentsTruncated** | **Boolean** |  |  [optional] |
|**funding** | **GitHubRepositoryFunding** |  |  [optional] |
|**communityFiles** | **List&lt;GitHubCommunityFile&gt;** |  |  [optional] |
|**metadataAvailable** | **Boolean** | Whether supplemental public REST metadata was available. |  [optional] |



